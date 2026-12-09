# Логгирование и Трассировка

Функции трассировки и логгирования в Волге основаны на [фреймворке tracing](https://docs.rs/tracing/latest/tracing/index.html) и поддерживают его для сбора структурированной диагностической информации на основе событий из коробки.
В дополнение к этому, вы можете настроить включение span/request/correction id в заголовки ответов, чтобы улучшить метрику observability вашего приложения.

Если вы не используете набор фич `full`, убедитесь, что вы включили фичу `tracing` в `Cargo.toml`, кроме того, вам необходимо установить библиотеки [`tracing`](https://crates.io/crates/tracing) и [`tracing-subscriber`](https://crates.io/crates/tracing-subscriber):

```toml
[dependencies]
volga = { version = "0.16", features = ["tracing"] }
tracing = "0.1"
tracing-subscriber = "0.3"
```

## Базовая конфигурация
```rust compile
use volga::{App, tracing::TracingConfig};
use tracing::trace;
use tracing_subscriber::prelude::*;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    // Настраиваем вывод логов в stdout
    tracing_subscriber::registry()
        .with(tracing_subscriber::fmt::layer())
        .init();
    
    let mut app = App::new();

    app.map_get("/tracing", || async {
        trace!("handling the request!");
        "Done!"
    });

    app.run().await
}
```
Приведенный выше код подразумевает базовую конфигурацию трассировки с выводом на stdout. После запуска этого кода в терминале вы должны увидеть следующее:
```bash
2025-01-23T13:09:30.616257Z  INFO volga::app: listening on: http://127.0.0.1:7878
```
Затем, если вы несколько раз вызовете конечную точку `GET http://127.0.0.1:7878/tracing`, и потом выключите сервер, вы должны увидеть в своем терминале что-то вроде этого:
```bash
2025-01-23T13:09:30.616257Z  INFO volga::app: listening on: http://127.0.0.1:7878
2025-01-23T13:09:37.633319Z TRACE request: tracing: handling the request!
2025-01-23T13:09:38.405932Z TRACE request: tracing: handling the request!
2025-01-23T13:09:39.084540Z TRACE request: tracing: handling the request!
2025-01-23T13:09:49.117861Z TRACE volga::app: shutdown signal received, not accepting new requests
2025-01-23T13:09:49.119618Z  INFO volga::app: shutting down the server...
```

## Подключение трассировочного middleware
Однако в приведенном выше примере, если вы проверите заголовки ответа, вы не найдете ничего, связанного со span id. Чтобы исправить это, вы можете использовать методы [`with_tracing()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_tracing) или [`set_tracing`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.set_tracing), которые включают низкоуровневое middleware, добавляющее этот заголовок.

```rust
use volga::{App, tracing::TracingConfig};
use tracing::trace;
use tracing_subscriber::prelude::*;

#[tokio::main]
async fn main() -> std::io::Result<()> {v
    // Настраиваем вывод логов в stdout
    tracing_subscriber::registry()
        .with(tracing_subscriber::fmt::layer())
        .init();

    // Настраиваем параметры трассировки
    let tracing = TracingConfig::new()
        .with_header();
    
    let mut app = App::new()
        .set_tracing(tracing);

    app.map_get("/tracing", || async {
        trace!("handling the request!");
        "Done!"
    });

    app.run().await
}
```
По умолчанию middleware добавляет заголовок HTTP-ответа `request-id`, но если вы хотите использовать свой собственный заголовок, вы можете настроить его с помощью метода [`with_header_name()`](https://docs.rs/volga/latest/volga/tracing/struct.TracingConfig.html#method.with_header_name) для [`TracingConfig`](https://docs.rs/volga/latest/volga/tracing/struct.TracingConfig.html):
```rust
let tracing = TracingConfig::new()
    .with_header()
    .with_header_name("x-correlation-id");
```
Затем, вы можете протестировать данный код, при помощи `curl`:
```bash
> curl -v --location "http://127.0.0.1:7878/tracing"
```
```bash
*   Trying 127.0.0.1:7878...
* Connected to 127.0.0.1 (127.0.0.1) port 7878
> GET /tracing HTTP/1.1
> Host: 127.0.0.1:7878
> User-Agent: curl/8.9.1
> Accept: */*
>
* Request completely sent off
< HTTP/1.1 200 OK
< server: Volga
< content-type: text/plain
< x-correlation-id: 2252074691592193
< content-length: 5
< date: Fri, 10 Jan 2025 14:14:37 GMT
<
Done!
```

## Поиск блокирующих запросов

Каждый воркер рантайма выполняет запросы многих соединений, по одному опросу за раз. Запрос, который не уступает управление, например долгое вычисление или блокирующий ввод-вывод через `std::fs` или синхронный драйвер базы данных, на всё это время останавливает остальные запросы своего воркера и виден только как задержка на посторонних маршрутах. [`with_slow_poll_warning()`](https://docs.rs/volga/latest/volga/tracing/struct.TracingConfig.html#method.with_slow_poll_warning) находит такой запрос: когда один его опрос держит воркер дольше порога, Волга пишет предупреждение с его методом и путём.
```rust compile
use std::time::Duration;
use volga::App;
use tracing_subscriber::prelude::*;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    tracing_subscriber::registry()
        .with(tracing_subscriber::fmt::layer())
        .init();

    let mut app = App::new()
        .with_tracing(|tracing| tracing.with_slow_poll_warning(Duration::from_millis(5)));

    // Blocks its worker for 50 ms on every request
    app.map_get("/report/{id}", |id: u32| async move {
        std::thread::sleep(Duration::from_millis(50));
        format!("report {id}")
    });

    app.run().await
}
```
Запрос `GET /report/42` пишет в лог:
```bash
2026-12-05T11:27:33.143565Z  WARN request{method=GET uri=/report/42}: volga::tracing: slow poll: a request held a runtime worker without yielding, which stalls every request on that worker; move blocking work to `volga::blocking`, `tokio::task::spawn_blocking` or an async API method=GET path="/report/42" held=51.359958ms threshold=5ms
```
Чтобы это исправить, перенесите работу в [`blocking`](/volga-docs/ru/advanced-patterns/blocking.html), в [`tokio::task::spawn_blocking`](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html) или на асинхронный API, здесь `tokio::time::sleep`.

* Замеряется каждый опрос middleware и обработчика запроса, от первого до того, как возвращён ответ. Тело ответа, которое передаётся после этого, как у `stream!` или `sse!`, и WebSocket-соединение после апгрейда не замеряются.
* Время берётся по часам, поэтому опрос, во время которого операционная система сняла поток с процессора, тоже считается.
* Путь пишется без строки запроса.
* Опрос должен доходить до `.await` за время от 10 до 100 микросекунд; порог в несколько миллисекунд ловит то, что важно, без лишнего шума.
* Предупреждение пишется событием `WARN` цели `volga::tracing` и видно, когда установлен подписчик. `with_header()` для него не нужен.

::: warning
По умолчанию предупреждение выключено, и тогда ни один запрос не замеряется. Когда оно включено, каждый опрос каждого запроса дважды читает часы, это около 1% серверного времени запроса с простым текстом, поэтому включайте его в разработке или пока ищете проблему, а не везде.
:::

Порог можно задать и в секции `[tracing]` [конфигурационного файла](/volga-docs/ru/middleware-infrastructure/config-files.html), где `0` означает «без предупреждения»:
```toml
[tracing]
slow_poll_warning_ms = 5
```

Полный пример можно найти [здесь](https://github.com/RomanEmreis/volga/blob/main/examples/tracing_example/src/main.rs)
