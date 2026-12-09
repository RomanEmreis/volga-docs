# Request cancellation

If a long-running task needs to be canceled upon a remote client closing the connection (e.g., closing a browser page), Volga supports tracking those scenarios by introducing a dedicated [`CancellationToken`](https://docs.rs/volga/latest/volga/http/endpoints/args/cancellation_token/type.CancellationToken.html) per HTTP request. Which is powered by [Tokio's](https://tokio.rs/) [`CancellationToken`](https://docs.rs/tokio-util/0.7.13/tokio_util/sync/struct.CancellationToken.html).

This is how it can be used:

```rust compile
use std::time::Duration;
use volga::{App, CancellationToken, ok};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // Example of long-running task
    app.map_get("/long-task", |cancellation_token: CancellationToken| async move {       
        // Running infinite loop until the remote client close the connection
        let mut interval = tokio::time::interval(Duration::from_millis(1000));

        while !cancellation_token.is_cancelled() {
            interval.tick().await;

            // Doing some long-running job...
        }

        ok!("done")
    });
    
    app.run().await
}
```
More robust version with using [`tokio::select!`](https://docs.rs/tokio/latest/tokio/macro.select.html):
```rust compile
use std::time::Duration;
use volga::{App, CancellationToken, ok};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // Example of long-running task
    app.map_get("/long-task", |cancellation_token: CancellationToken| async move {
        // Running infinite loop until the remote client close the connection
        tokio::select! {
            _ = cancellation_token.cancelled() => (),
            result = long_running_task() => ()
        }
        
        ok!("done")
    });
    
    app.run().await
}

async fn long_running_task() {
    let mut interval = tokio::time::interval(Duration::from_millis(100));
    loop {
        interval.tick().await;
        
        // Doing some long-running job...
    }
}
```
In the example above, when a remote client cancels the request, the [`cancellation_token.cancelled()`](https://docs.rs/tokio-util/0.7.13/tokio_util/sync/struct.CancellationToken.html#method.cancelled) will be finished first, and then [`tokio::select!`](https://docs.rs/tokio/latest/tokio/macro.select.html) will cancel the `long_running_task()`.

This feature could help save a lot of computing resources, preventing long-running tasks from running for nothing, while fast, small tasks that run faster than 300 ms won't be affected.

## When the Token Is Cancelled

Each request has a token of its own. It is cancelled when:

* the client gives up on the request before it is answered: it closes the connection or, over HTTP/2, resets the request's stream. Volga drops the handler then, and the token tells the work it handed off;
* the connection fails, or a [graceful shutdown](/volga-docs/en/reliability-observability/graceful-shutdown.html#shutdown-timeout) runs out of time and closes it.

A shutdown that has just started does not cancel it, since requests in flight are still answered; a handler that should wind down with the server takes a [`ShutdownHandle`](/volga-docs/en/reliability-observability/graceful-shutdown.html#ending-long-lived-responses) instead.

Once the request is answered, its token stays with the connection: work handed off with it runs until the connection fails or a shutdown timeout closes it. The body of a streamed response is not watched. When its client goes away, the body is dropped, and what feeds it learns that through it: a stream built in the response stops with it, and a task sending through a channel sees the channel closed.

The token matters most for work that outlives the handler: a task it spawned, or a [`blocking`](/volga-docs/en/advanced-patterns/blocking.html#cancellation) body checking `is_cancelled()` as it goes. A middleware and the handler of one request get the same token, and a request that never takes it does not create one. Cancelling the token from a handler notifies its clones and closes nothing.

[Here](https://docs.rs/tokio-util/latest/tokio_util/sync/struct.CancellationToken.html) you can find some additional information about `CancellationToken`.
