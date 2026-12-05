# Server-Sent Events (SSE)

Волга включает встроенную поддержку [Server-Sent Events (SSE)](https://developer.mozilla.org/ru/docs/Web/API/Server-sent_events), что позволяет вам реализовать одностороннюю связь в реальном времени от сервера к клиенту в ваших веб-приложениях. Эта функция доступна по умолчанию и совместима с протоколами HTTP/1 и HTTP/2.

# Базовая реализация

В примере ниже показано, как создать простую конечную точку SSE. Она сопоставляет запрос `GET` с маршрутом `/events`, устанавливает Content Type как `text/event-stream` и непрерывно отправляет сообщение `"Hello, world!"` раз в секунду, пока клиент не отключится:

```rust compile
use volga::{App, http::sse::Message, sse_stream};
use std::time::Duration;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    app.map_get("/events", || async {
        // Создаем поток сообщений с отправкой раз в секунду
        sse_stream! {
            loop {
                yield Message::new().data("Hello, world!");
            
                tokio::time::sleep(Duration::from_secs(1)).await;
            }
        }
    });

    app.run().await
}
```

## Настройка сообщений

Волга предоставляет структуру [`Message`](https://docs.rs/volga/latest/volga/http/endpoints/args/sse/struct.Message.html), которая поможет вам создавать и настраивать сообщения SSE.

Для простых текстовых сообщений используйте метод [`data()`](https://docs.rs/volga/latest/volga/http/endpoints/args/sse/struct.Message.html#method.data), как показано выше. Если вам необходимо отправить структурированные данные, такие как JSON, используйте метод [`json()`](https://docs.rs/volga/latest/volga/http/endpoints/args/sse/struct.Message.html#method.json), который принимает любой тип, реализующий типаж [`serde::Serialize`](https://docs.rs/serde/1.0.219/serde/ser/trait.Serialize.html):

```rust compile-fragment
use volga::http::sse::Message;
use serde::Serialize;

#[derive(Serialize)]
struct SseData {
    data: String,
}

let payload = SseData { data: "Hello, world!".into() };
Message::new().json(payload);
```

В дополнение к этому, `Message` также поддерживает настройку имени события (поле `event`), идентификатора (поле `id`), комментариев (поле `comment`) и интервала попыток повторного подключения клиента (поле `retry`). Подробную информацию о формате сообщения SSE см. в [руководстве MDN](https://developer.mozilla.org/ru/docs/Web/API/Server-sent_events/Using_server-sent_events#%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82_%D0%BF%D0%BE%D1%82%D0%BE%D0%BA%D0%B0_%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9).

## Переводы строк в значении

Поток событий заканчивает строку на `\n`, `\r` или `\r\n`. Перевод строки, записанный в поле как есть, закончил бы это поле, и клиент прочитал бы остаток значения как новые поля события: его тип, идентификатор или дополнительные данные. `Message` удерживает каждое значение внутри его поля, поэтому текст из запроса можно класть в событие как есть:

* [`data()`](https://docs.rs/volga/latest/volga/http/endpoints/args/sse/struct.Message.html#method.data), `append()` и `comment()` ставят каждую строку значения, разбитого по `\n`, `\r` или `\r\n`, на отдельную строку. Клиент склеивает строки `data` обратно через `\n`.
* `event()` и `id()` занимают одну строку и берут значение до первого перевода строки.
* `json()` пишет компактный JSON, в котором нет переводов строк, а [`RawValue`](https://docs.rs/serde_json/latest/serde_json/value/struct.RawValue.html) разбивает так же, как `data()`.

```rust compile-fragment
use volga::http::sse::Message;

let text = "hi\revent: admin";
Message::new().event("chat").data(text);
```

Это сообщение уходит строками ниже, и клиент получает одно событие `chat` с данными `hi\nevent: admin`:

```text
event: chat
data: hi
data: event: admin

```

## Завершение потока при остановке сервера

SSE-поток, который сам по себе не заканчивается, держит соединение открытым, пока его не закроет [таймаут завершения](/volga-docs/ru/reliability-observability/graceful-shutdown.html#таимаут-завершения). Чтобы завершить поток сразу, как только началась остановка, примите экстрактор [`ShutdownHandle`](https://docs.rs/volga/latest/volga/app/shutdown/struct.ShutdownHandle.html) и оборвите поток по его future `cancelled()`:

```rust compile
use std::time::Duration;
use futures_util::StreamExt;
use volga::{App, ShutdownHandle, http::sse::{Message, SseStream}, sse_stream};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    app.map_get("/events", |shutdown: ShutdownHandle| async move {
        let events = sse_stream! {
            loop {
                yield Message::new().data("Hello, world!");
                tokio::time::sleep(Duration::from_secs(1)).await;
            }
        };
        SseStream::new(events.take_until(shutdown.cancelled()))
    });

    app.run().await
}
```

Полный пример использования можно так же найти по по [ссылке](https://github.com/RomanEmreis/volga/blob/main/examples/sse/src/main.rs).
