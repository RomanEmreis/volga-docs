# Версии и методы HTTP

## HTTP/1 и HTTP/2
Версию HTTP можно настроить.
Если добавить Волгу вот так, по умолчанию используется HTTP/1:
```toml
[dependencies]
volga = { version = "0.18" }
```
Чтобы включить HTTP/2, добавьте фичу `http2` или используйте `full`:
```toml
[dependencies]
volga = { version = "0.18", features = ["full"] }
```
При использовании `full` HTTP/2 применяется, если это возможно, иначе автоматически используется HTTP/1.

### Потоки HTTP/2 в задаче соединения

По умолчанию каждый поток HTTP/2 — отдельная задача. В многопоточном рантайме эти задачи забирают другие воркеры, поэтому ответ будит задачу соединения из другого потока, и обе стороны соперничают за блокировку соединения. [`with_max_local_streams()`](https://docs.rs/volga/latest/volga/limits/struct.Http2Limits.html#method.with_max_local_streams) выполняет до заданного числа потоков соединения в его собственной задаче, где они опрашиваются вместе с ним, а их кадры уходят одной записью:

```rust compile
use volga::{App, Limit};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new()
        .with_http2_limits(|limits| limits.with_max_local_streams(Limit::Limited(16)));

    app.run().await
}
```

В бенчмарке это сократило серверное CPU на запрос HTTP/2 примерно вдвое, и в открытом виде, и через TLS. Возможность экспериментальная и по умолчанию выключена.

* **Начинайте с `Limit::Limited(16)`.** Соединение, у которого в работе больше потоков, порождает остальные как раньше, поэтому по-прежнему использует больше одного ядра. `Limit::Default` и `Limit::Limited(0)` оставляют каждый поток отдельной задачей.
* **Избегайте `Limit::Unlimited`, если несколько соединений несут много запросов сразу**, как от прокси: каждое соединение тогда выполняется на одном ядре. С 2 соединениями по 100 потоков и обработчиками, считающими около 30 µs, он обслужил на 60% меньше запросов, чем по умолчанию.
* **Соединения HTTP/1 не затрагиваются.** Сервер, говорящий на обоих протоколах, различает соединение по первым байтам.

::: warning Не блокируйте эти потоки
Поток в задаче соединения делит поток ОС с соединением и другими его потоками, поэтому обработчик, который блокирует или долго считает, задерживает их все, включая чтение и запись самого соединения. Выполняйте такой обработчик через [`blocking`](/volga-docs/ru/advanced-patterns/blocking.html), а блокирующие находите [предупреждением о медленном опросе](/volga-docs/ru/reliability-observability/tracing.html#поиск-блокирующих-запросов).
:::

## Таймаут чтения заголовков

Клиент, который присылает начало запроса по байту, держит соединение сколько захочет; так же и клиент, который подключился и ничего не прислал или так и не завершил TLS-рукопожатие. Нескольких таких хватает, чтобы занять все разрешения [`with_max_connections()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_max_connections). Поэтому у клиента есть **30 секунд** на строку запроса и заголовки, прежде чем соединение будет закрыто. [`with_header_read_timeout()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_header_read_timeout) задаёт другой предел:

```rust compile
use std::time::Duration;
use volga::{App, Limit};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new()
        .with_header_read_timeout(Limit::Limited(Duration::from_secs(10)));

    app.run().await
}
```

или ключом `header_read_timeout_secs` секции `[server]` в [файле конфигурации](/volga-docs/ru/middleware-infrastructure/config-files.html#встроенные-секции), где `0` означает отсутствие таймаута:

```toml
[server]
header_read_timeout_secs = 10
```

* Тот же таймаут ограничивает и то, что идёт до заголовков: [TLS-рукопожатие](/volga-docs/ru/protocols-realtime/https.html) и первые байты, по которым сервер с HTTP/1 и HTTP/2 сразу или с [WebSocket](/volga-docs/ru/protocols-realtime/ws.html) определяет протокол. На каждый из этих шагов отводится весь таймаут. Порт [перенаправления на HTTPS](/volga-docs/ru/protocols-realtime/https.html#перенаправление-https) ограничен так же.
* Таймер идёт всякий раз, когда сервер ждёт запрос, поэтому он закрывает и соединение HTTP/1 keep-alive, простоявшее столько же между запросами. Пока работает обработчик или читается тело, он не идёт. Соединение, закрытое им, пишется в лог на уровне `debug`, а не `error`.
* После preface соединение HTTP/2 таймером не ограничивается: его запросы — это кадры в уже установленном соединении. Метод доступен с фичей `http1` или `tls`.
* `Limit::Default` означает 30 секунд, `Limit::Unlimited` — отсутствие таймаута, а `Limit::Limited(Duration::ZERO)` вызывает панику.
* hyper держит один таймер на соединение и перезапускает его для заголовков каждого запроса. В бенчмарке HTTP/1 с plain text примерно на миллионе запросов в секунду таймаут стоил 2,8% пропускной способности, около 280 нс серверного времени на запрос (hyper 1.13.1, tokio 1.54). Сервер за прокси, который сам ограничивает медленных клиентов, может выключить его через `Limit::Unlimited`.

::: warning
Таймаут закрывает и соединение HTTP/1 keep-alive, простоявшее без запросов 30 секунд. Прокси или пул соединений, который держит простаивающие соединения с сервером дольше, может отправить запрос в соединение, которое сервер как раз закрывает, и такой запрос завершится ошибкой. Держите таймаут простоя пула меньше серверного или увеличьте серверный: nginx, например, по умолчанию держит простаивающие соединения с upstream 60 секунд (`keepalive_timeout` в `upstream`).
:::

## Заголовок `Host`

Запрос HTTP/1.1 называет хост, которому адресован, в `Host`, и RFC 9112 §3.2 требует от сервера отклонять запрос, где он указан неверно. Поэтому сервер отвечает `400 Bad Request`, до того как выполнится любое middleware или обработчик, на:

* запрос HTTP/1.1 без `Host`;
* запрос с несколькими заголовками `Host`;
* запрос, у которого `Host` пуст или содержит байт, которого не может быть в `host[:port]`, например userinfo (`user@`), путь, пробел или байт не из ASCII.

```
> GET / HTTP/1.1
> Host: a
> Host: b

< HTTP/1.1 400 Bad Request
< content-type: text/plain; charset=utf-8
<
Multiple Host headers.
```

Проверяются байты значения, а не его грамматика, поэтому скобки IP-литерала и цифры порта оставлены тому, кто его читает. Значение не проверяется, когда цель запроса сама называет authority (`GET http://example.com/ HTTP/1.1` или цель `CONNECT`), которая важнее `Host`, а запрос HTTP/1.0 по-прежнему может прийти без него. Запросы HTTP/2 передают authority в псевдозаголовке и не затрагиваются.

[`without_host_validation()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.without_host_validation) выключает проверку для клиентов, которые нельзя исправить:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new().without_host_validation();

    app.run().await
}
```

или ключ `host_validation` секции `[server]` в [файле конфигурации](/volga-docs/ru/middleware-infrastructure/config-files.html#встроенные-секции):

```toml
[server]
host_validation = false
```

::: warning
Выключайте её только за прокси, который сам не зависит от `Host`. Кеш или прокси, читающий один из двух заголовков `Host`, пока приложение читает другой, — причина, по которой проверка существует, а с выключенной проверкой экстрактор [`Header<Host>`](/volga-docs/ru/requests-responses/headers.html) читает первое из нескольких значений.
:::

## TCP-соединения

### `TCP_NODELAY`

Сервер включает `TCP_NODELAY` на своих соединениях, то есть выключает алгоритм Нейгла: запись уходит сразу, какой бы маленькой она ни была. С алгоритмом Нейгла небольшая запись, идущая следом за другой, например событие SSE, фрагмент потокового ответа или кадр WebSocket, может ждать отложенного подтверждения (delayed ACK) от клиента, в Linux до 40 мс. [`without_no_delay()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.without_no_delay) выключает `TCP_NODELAY` — для сервера, который делает много мелких записей и которому число пакетов важнее задержки:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new().without_no_delay();

    app.run().await
}
```

### Очередь соединений

Соединение, завершившее TCP-рукопожатие, ждёт в очереди, пока сервер его не примет, и `run()` запрашивает очередь длиной 1024. Когда очередь заполнена, ядро отбрасывает новое соединение, и его клиент повторяет попытку через секунду или больше, так что всплеск новых соединений выглядит как запросы, которые выполняются на секунду дольше. [`with_backlog()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_backlog) задаёт другую длину:

```rust compile
use volga::App;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let app = App::new().with_backlog(4096);

    app.run().await
}
```

* Ядро ограничивает длину своим пределом: `net.core.somaxconn` в Linux, 4096 с Linux 5.4, и `kern.ipc.somaxconn` в macOS, по умолчанию 128.
* Слушатель, переданный в `run_with_listener()` или `run_with_std_listener()`, сохраняет очередь, с которой был создан, поэтому задавайте длину там, где его создаёте.
* Ни у одной из этих настроек нет ключа в [файле конфигурации](/volga-docs/ru/middleware-infrastructure/config-files.html#встроенные-секции).

## HTTP-методы
Для каждого стандартного глагола в Волге есть именованный метод `map_*` — он регистрируется на [`App`](https://docs.rs/volga/latest/volga/app/struct.App.html) или на [`RouteGroup`](https://docs.rs/volga/latest/volga/routing/struct.RouteGroup.html):

```rust compile-fragment
app.map_get("/items", || async { ok!("list") });
app.map_post("/items", || async { ok!("created") });
app.map_put("/items/{id}", || async { ok!("updated") });
app.map_patch("/items/{id}", || async { ok!("patched") });
app.map_delete("/items/{id}", || async { ok!("deleted") });
app.map_head("/items", || async { ok!() });
app.map_options("/items", || async { ok!() });
app.map_trace("/items", || async { ok!() });
```

::: tip
Запрос `HEAD`, у которого нет собственного маршрута, обрабатывается маршрутом `GET` для того же пути — через middleware и политику CORS этого маршрута, — поэтому [`map_head`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_head) нужен только для собственной реализации. См. [Свои обработчики HEAD, OPTIONS и TRACE](/volga-docs/ru/advanced-patterns/custom-trace-opt-head.html).
:::

### Метод `QUERY`
Волга поддерживает HTTP-метод `QUERY` — безопасный идемпотентный глагол с телом запроса, для поисковых запросов, которые слишком велики или слишком структурированы для строки запроса URI.

Обработчик регистрируется через [`map_query()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_query):

```rust compile
use volga::{App, Json, ok};
use serde::Deserialize;

#[derive(Deserialize)]
struct SearchQuery {
    criteria: String
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    app.map_query("/search", |query: Json<SearchQuery>| async move {
        // выполняем поиск по query.criteria...
        ok!("search results...")
    });

    app.run().await
}
```

Проверить можно через `curl`:
```bash
> curl -X QUERY "http://localhost:7878/search" -H "Content-Type: application/json" -d '{"criteria":"volga"}'
```

::: warning
Не путайте [`map_query()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map_query) с экстрактором [`Query<T>`](/volga-docs/ru/getting-started/query-params.html): первый регистрирует маршрут для **глагола** `QUERY`, второй читает **строку запроса** URI любого запроса.
:::

::: tip
Сложные критерии выборки лучше передавать в теле запроса `QUERY`. Параметры строки запроса стоит оставить для метаданных, влияющих на маршрутизацию и кеширование: тенант, локаль, версия, флаги, совместимость пагинации.
:::

### Произвольный метод
Метод [`map()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map) регистрирует маршрут для любого HTTP-метода. Это удобно, когда глагол известен только во время выполнения, когда один обработчик обслуживает несколько методов, или для нестандартных глаголов:

```rust compile
use volga::{App, ok};
use volga::http::Method;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    app.map(Method::GET, "/hello", || async {
        ok!("Hello, World!")
    });

    // строковый глагол и шаблон, собранный во время выполнения, тоже работают
    app.map("QUERY", format!("/search/{}", "v1"), || async {
        ok!("search results...")
    });

    app.run().await
}
```

Аргумент `method` принимает всё, что преобразуется в [`Method`](https://docs.rs/http/latest/http/method/struct.Method.html), включая строковые глаголы, а шаблон — как заимствованный `&str` (без аллокации), так и владеющий `String`, собранный во время выполнения.

::: warning
[`map()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.map) **паникует**, если метод не преобразуется в корректный [`Method`](https://docs.rs/http/latest/http/method/struct.Method.html). Маршруты регистрируются на старте, поэтому некорректный глагол — это ошибка программиста, а не состояние времени выполнения.
:::
