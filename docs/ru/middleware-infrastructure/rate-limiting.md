# Rate Limiting

Волга предоставляет высокопроизводительную систему ограничения скорости запросов для HTTP API и микросервисов.
Из коробки доступны четыре алгоритма, гибкие ключи партиционирования, подключаемые хранилища и возможность применения на уровне всего приложения, группы маршрутов или отдельного маршрута.

Это руководство демонстрирует основы на примере алгоритма **Token Bucket** — хороший выбор по умолчанию, который позволяет контролируемые всплески нагрузки, сохраняя при этом стабильную среднюю скорость.

## Включение Rate Limiting

Rate limiting — опциональная фича. Включите её в `Cargo.toml`:

```toml
[dependencies]
volga = { version = "0.18", features = ["rate-limiting"] }
```

Или включите все фичи сразу:

```toml
[dependencies]
volga = { version = "0.18", features = ["full"] }
```

## Основные концепции

### Политика

**Политика** описывает поведение rate limiting:

* Алгоритм (например, token bucket, fixed window)
* Параметры ограничения (ёмкость, скорость пополнения, размер окна и т.д.)
* Опциональный период вытеснения для очистки состояния неактивных клиентов
* Опциональное имя — полезно, когда разным маршрутам нужны разные лимиты

Политики настраиваются один раз на уровне приложения.

Запрос сверх ограничения отклоняется с `429 Too Many Requests`. Отказ — это ошибка, поэтому он доходит до [`map_err` и `map_problem`](/volga-docs/ru/reliability-observability/errors.html#ошибки-которые-создает-волга), как любая другая.

### Ключ партиционирования (Partition Key)

**Ключ партиционирования** определяет, как запросы группируются для подсчёта.

Типичные примеры:

* IP-адрес клиента
* HTTP-заголовок (например, `x-api-key`)
* Идентификатор аутентифицированного пользователя
* Параметр запроса или пути

Волга предоставляет готовые вспомогательные функции в модуле `volga::rate_limiting::by`.

### Область применения

Middleware для rate limiting можно подключить на трёх уровнях:

* **Глобально** — ко всем входящим запросам
* **Группа маршрутов** — к набору маршрутов с общим префиксом
* **Отдельный маршрут** — к конкретному endpoint'у

::: warning
**Глобально** означает все входящие запросы, включая те, что не совпали ни с одним маршрутом, — а именно такие в основном и шлёт сканер или наивный флуд. Рассчитывайте бюджет по реальному трафику, а не по количеству маршрутов, а middleware, который должен пропускать несовпавшие запросы, снабдите проверкой [`matched_route()`](https://docs.rs/volga/latest/volga/middleware/struct.HttpContext.html#method.matched_route).
:::

## Определение политики Token Bucket

Token bucket начинается заполненным (до `capacity` токенов) и пополняется с постоянной скоростью. Каждый запрос потребляет один токен. Когда корзина пуста, запросы отклоняются до тех пор, пока токены не пополнятся.

```rust compile-fragment
use volga::rate_limiting::TokenBucket;

let bucket = TokenBucket::new(10, 5.0);
```

Это создаёт корзину с **ёмкостью 10 токенов** и **скоростью пополнения 5 токенов в секунду** — допуская короткие всплески до 10 запросов при средней скорости 5 запросов/сек.

### Именованные политики

Когда разным частям вашего API нужны разные лимиты, дайте каждой политике имя:

```rust
let standard = TokenBucket::new(10, 5.0)
    .with_name("standard");

let premium = TokenBucket::new(100, 50.0)
    .with_name("premium");
```

### Вытеснение (Eviction)

Состояние клиента, который перестал присылать запросы, через некоторое время удаляется, поэтому ограничитель не растёт с каждым новым клиентом. По умолчанию это 60 секунд для Token Bucket и GCRA и два окна для оконных алгоритмов. Его можно хранить дольше:

```rust
use std::time::Duration;

let bucket = TokenBucket::new(10, 5.0)
    .with_eviction(Duration::from_secs(300));
```

Клиент, чьё состояние удалено, начинает с полного лимита, поэтому состояние всегда хранится до тех пор, пока лимит не восстановился бы сам: `capacity / refill_rate` секунд для Token Bucket, `burst / rate_per_second` для GCRA, одно окно для Fixed Window и два для Sliding Window. Более короткий период, в том числе период по умолчанию, увеличивается до этого времени.

::: warning
Token Bucket со скоростью пополнения `0.0` не восстанавливается никогда, поэтому после периода вытеснения его клиент получает новое ведро. Задайте в `with_eviction()` время, на которое ведра должно хватить.
:::

## Регистрация политик

Зарегистрируйте политики в приложении перед их применением:

```rust
use volga::App;

let mut app = App::new()
    .with_token_bucket(standard)
    .with_token_bucket(premium);
```

На этом этапе политики существуют, но ещё **не активны** — их нужно применить к маршрутам.

## Применение Rate Limiting

### Глобально

Применение rate limiting ко всем входящим запросам:

```rust compile-fragment
use volga::rate_limiting::by;

app.use_token_bucket(by::ip());
```

Это ограничивает каждого клиента по его IP-адресу, используя политику token bucket по умолчанию (без имени).

### Использование именованной политики

```rust
app.use_token_bucket(by::ip().using("standard"));
```

### На уровне маршрута

```rust
app.map_get("/upload", upload_handler)
    .token_bucket(by::ip());
```

Или с именованной политикой:

```rust
app.map_get("/upload", upload_handler)
    .token_bucket(by::ip().using("premium"));
```

### На уровне группы маршрутов

```rust
app.group("/api", |api| {
    api.token_bucket(by::header("x-api-key").using("standard"));

    api.map_get("/status", status_handler);
    api.map_post("/upload", upload_handler);
});
```

## Вспомогательные функции для ключей партиционирования

Волга предоставляет встроенные экстракторы для типичных ключей партиционирования:

```rust
by::ip()                // IP-адрес клиента
by::header("x-api-key") // Значение HTTP-заголовка
by::query("tenant_id")  // Параметр строки запроса
by::path("user_id")     // Параметр пути
```

При включённой аутентификации:

```rust
by::user(|claims| claims.sub.as_str())
```

Запрос без заголовка или параметра строки запроса, который называет `by::header` или `by::query`, отклоняется с `400 Bad Request`.

Также можно комбинировать несколько rate limiter'ов с разными ключами, наслаивая middleware.

### За прокси

За обратным прокси каждый запрос приходит от прокси, поэтому `by::ip()` подводит всех клиентов под один лимит. Назовите прокси, которым доверяете, через [`with_trusted_proxies()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_trusted_proxies), и `by::ip()` возьмёт адрес клиента из заголовка `X-Forwarded-For`, который они пишут:

```rust compile
use std::net::Ipv4Addr;
use volga::{App, rate_limiting::{TokenBucket, by}};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new()
        .with_token_bucket(TokenBucket::new(10, 5.0))
        .with_trusted_proxies([Ipv4Addr::new(10, 0, 0, 1)]);

    app.use_token_bucket(by::ip());

    app.run().await
}
```

Для прокси, который вместо него пишет `Forwarded` (RFC 7239), используйте [`TrustedProxy::forwarded()`](https://docs.rs/volga/latest/volga/rate_limiting/struct.TrustedProxy.html#method.forwarded):

```rust compile-fragment
use volga::rate_limiting::TrustedProxy;

let app = App::new()
    .with_trusted_proxies([
        TrustedProxy::x_forwarded_for([10, 0, 0, 1]),
        TrustedProxy::forwarded([10, 0, 0, 2]),
    ]);
```

* Заголовок читается, только если запрос пришёл от одного из этих прокси.
* Адреса читаются от последнего к первому, по всем строкам заголовка, и первый, который не принадлежит доверенному прокси, — это адрес клиента. После адреса другого доверенного прокси следующий читается из того заголовка, который пишет этот прокси. Адрес может быть с портом, как `192.0.2.1:80` или `[2001:db8::1]:80`.
* Элемент без адреса, например `unknown`, останавливает поиск, и запрос засчитывается самому прокси.

::: warning Укажите заголовок, который пишет прокси
Остальные заголовки прокси обычно передаёт без изменений, поэтому клиент может написать в них любой адрес и обойти лимит. Проверьте настройки прокси: например, nginx добавляет адрес клиента в `X-Forwarded-For` только с `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`.
:::

## Другие алгоритмы

Помимо **Token Bucket**, Волга поддерживает ещё три алгоритма:

| Алгоритм | Подходит для | Паттерн методов |
|---|---|---|
| **Fixed Window** | Простой подсчёт запросов за временное окно | `.with_fixed_window()` / `.fixed_window()` |
| **Sliding Window** | Более плавное распределение без всплесков на границах окон | `.with_sliding_window()` / `.sliding_window()` |
| **GCRA** | Точное распределение с настраиваемой допустимой нагрузкой | `.with_gcra()` / `.gcra()` |

Каждый алгоритм следует одному и тому же паттерну регистрации и применения. Например, для Fixed Window:

```rust
use std::time::Duration;
use volga::rate_limiting::FixedWindow;

let mut app = App::new()
    .with_fixed_window(FixedWindow::new(100, Duration::from_secs(30)));

app.use_fixed_window(by::ip());
```

## Подключаемые хранилища (Pluggable Store)

По умолчанию все алгоритмы используют in-memory хранилище на основе конкурентной хэш-таблицы (`DashMap`). Это отлично работает для развёртываний на одном инстансе.

Для распределённых сценариев (например, несколько инстансов за балансировщиком нагрузки) можно реализовать собственное хранилище — например, на основе Redis — имплементировав соответствующий trait:

| Алгоритм | Store trait |
|---|---|
| Token Bucket | `TokenBucketStore` |
| Fixed Window | `FixedWindowStore` |
| Sliding Window | `SlidingWindowStore` |
| GCRA | `GcraStore` |

Store trait'ы определены в крейте `volga_rate_limiter`, и каждый требует реализации одной атомарной операции:

```rust compile
use volga::rate_limiting::TokenBucketStore;
use volga::rate_limiting::TokenBucketParams;

struct MyRedisStore { /* ... */ }

impl TokenBucketStore for MyRedisStore {
    fn try_consume(&self, params: TokenBucketParams) -> bool {
        let key = params.key;
        let capacity = params.capacity_scaled;
        // ... ваша логика Redis здесь
        true
    }
}
```

Политики `App` держат состояние в памяти, поэтому rate limiter с собственным хранилищем применяет middleware. Ключ запроса оно получает от [вспомогательной функции](#вспомогательные-функции-для-ключеи-партиционирования):

```rust
use std::sync::Arc;
use volga::{App, status};
use volga::rate_limiting::{RateLimitKey, RateLimiter, TokenBucketRateLimiter, by};

let limiter = Arc::new(TokenBucketRateLimiter::with_store(10, 5.0, MyRedisStore::new()));

let mut app = App::new();

app.wrap(move |ctx, next| {
    let limiter = limiter.clone();
    async move {
        let key = by::ip().extract(ctx.request())?;
        if limiter.check(key) {
            next(ctx).await
        } else {
            status!(429, "Rate limit exceeded")
        }
    }
});
```

:::tip
Бэкенды со встроенной поддержкой TTL (как Redis) могут пропустить ручной шаг вытеснения — параметры grace period предусмотрены для in-memory хранилищ, выполняющих ленивую очистку. TTL не должен быть короче grace period из параметров: ключ, удалённый раньше, возвращает клиенту полный лимит.
:::

### Общий секрет

Вспомогательные функции хешируют прочитанное значение с секретом. По умолчанию секрет в каждом процессе случаен, поэтому у одного клиента в каждом из них свой ключ. Если процессы делят хранилище, задайте общий секрет через [`with_rate_limit_secret()`](https://docs.rs/volga/latest/volga/app/struct.App.html#method.with_rate_limit_secret), иначе каждый процесс считает запросы отдельно:

```rust compile-fragment
let secret = std::env::var("RATE_LIMIT_SECRET")
    .expect("RATE_LIMIT_SECRET must be set");

let app = App::new()
    .with_rate_limit_secret(secret);
```

Длина секрета — не меньше 16 байт; более короткий останавливает приложение при старте.

::: warning
Сгенерируйте секрет случайно и не храните его в исходном коде. Клиент, который его знает, может подобрать адрес или имя с тем же ключом, что у другого клиента, и израсходовать лимит этого клиента.
:::

## Полный пример

Полный рабочий пример со всеми четырьмя алгоритмами можно посмотреть [здесь](https://github.com/RomanEmreis/volga/blob/main/examples/rate_limiting/src/main.rs).
