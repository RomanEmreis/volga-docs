# Server-Sent Events (SSE)

Volga includes built-in support for [Server-Sent Events (SSE)](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events), allowing you to implement real-time, one-way communication from the server to the client in your web applications. This feature is available by default and is compatible with both HTTP/1 and HTTP/2 protocols.

## Basic Usage

The example below demonstrates how to create a simple SSE endpoint. It maps a `GET` request to `/events`, sets the `text/event-stream` content type, and continuously sends the message `"Hello, world!"` once per second until the client disconnects:

```rust compile
use volga::{App, http::sse::Message, sse_stream};
use std::time::Duration;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    app.map_get("/events", || async {
        // Create a stream of messages sent every second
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

## Customizing Messages

Volga provides the [`Message`](https://docs.rs/volga/latest/volga/http/endpoints/args/sse/struct.Message.html) struct to help you build and customize SSE messages.

For simple text messages, use the [`data()`](https://docs.rs/volga/latest/volga/http/endpoints/args/sse/struct.Message.html#method.data) method as shown above. If you need to send structured data, such as JSON, use the [`json()`](https://docs.rs/volga/latest/volga/http/endpoints/args/sse/struct.Message.html#method.json) method, which accepts any type that implements the [`serde::Serialize`](https://docs.rs/serde/1.0.219/serde/ser/trait.Serialize.html) trait:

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

In addition to setting the message data, the `Message` builder also supports customization of the event name, ID, comments, and client reconnection retry interval. For details on the SSE message format, refer to [MDN's guide](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events#event_stream_format).

## Line Breaks in a Value

An event stream ends a line at `\n`, `\r` or `\r\n`. A line break written into a field as it is would end the field, and the client would read the rest of the value as more fields of the event: its type, its id or more data. `Message` keeps each value inside its field, so text from a request can go into an event as it is:

* [`data()`](https://docs.rs/volga/latest/volga/http/endpoints/args/sse/struct.Message.html#method.data), `append()` and `comment()` put each line of the value, split at `\n`, `\r` or `\r\n`, on a line of its own. The client joins the lines of `data` back with `\n`.
* `event()` and `id()` hold one line, and take the value up to its first line break.
* `json()` writes compact JSON, which holds no line break, and splits a [`RawValue`](https://docs.rs/serde_json/latest/serde_json/value/struct.RawValue.html) the way `data()` does.

```rust compile-fragment
use volga::http::sse::Message;

let text = "hi\revent: admin";
Message::new().event("chat").data(text);
```

This message is sent as the lines below, and the client receives one `chat` event whose data is `hi\nevent: admin`:

```text
event: chat
data: hi
data: event: admin

```

## Ending the Stream on Shutdown

An SSE stream that never ends on its own keeps its connection open until the [shutdown timeout](/volga-docs/en/reliability-observability/graceful-shutdown.html#shutdown-timeout) closes it. To end it as soon as a shutdown starts, take the [`ShutdownHandle`](https://docs.rs/volga/latest/volga/app/shutdown/struct.ShutdownHandle.html) extractor and stop the stream on its `cancelled()` future:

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

You may also find a full example [here](https://github.com/RomanEmreis/volga/blob/main/examples/sse/src/main.rs).
