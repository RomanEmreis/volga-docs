# Отмена запросов

Если необходимо отменить длительную задачу при закрытии соединения удаленным клиентом (например, при закрытии страницы браузера), Волга поддерживает отслеживание таких сценариев, вводя [`CancellationToken`](https://docs.rs/volga/latest/volga/http/endpoints/args/cancellation_token/type.CancellationToken.html) для каждого HTTP-запроса. Который работает поверх [`CancellationToken`](https://docs.rs/tokio-util/0.7.13/tokio_util/sync/struct.CancellationToken.html) среды [Tokio](https://tokio.rs/).

Вот как это можно использовать:

```rust compile
use std::time::Duration;
use volga::{App, CancellationToken, ok};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // Пример длительной задачи
    app.map_get("/long-task", |cancellation_token: CancellationToken| async move {       
        // Запускаем бесконечный цикл, пока клиент не разорвет соединение
        let mut interval = tokio::time::interval(Duration::from_millis(1000));

        while !cancellation_token.is_cancelled() {
            interval.tick().await;

            // Выполняем длительную задачу...
        }

        ok!("done")
    });
    
    app.run().await
}
```
Более продвинутый вариант с использованием [`tokio::select!`](https://docs.rs/tokio/latest/tokio/macro.select.html):
```rust compile
use std::time::Duration;
use volga::{App, CancellationToken, ok};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // Пример длительной задачи
    app.map_get("/long-task", |cancellation_token: CancellationToken| async move {
        // Запускаем бесконечный цикл, пока клиент не разорвет соединение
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
        
        // Выполняем длительную задачу...
    }
}
```
В приведенном выше примере, когда удаленный клиент отменяет запрос, сначала будет завершен [`cancellation_token.cancelled()`](https://docs.rs/tokio-util/0.7.13/tokio_util/sync/struct.CancellationToken.html#method.cancelled), а затем [`tokio::select!`](https://docs.rs/tokio/latest/tokio/macro.select.html) отменит `long_running_task()`.

Эта функция может помочь сэкономить много вычислительных ресурсов, предотвращая бесполезное выполнение длительных задач, в то время как быстрые, небольшие задачи, которые выполняются быстрее 300 мс, не будут затронуты.

## Когда токен отменяется

У каждого запроса свой токен. Он отменяется, когда:

* клиент отказывается от запроса, не дождавшись ответа: закрывает соединение или, в HTTP/2, сбрасывает поток запроса. Тогда Волга уничтожает обработчик, а токен оповещает работу, которую тот передал дальше;
* соединение обрывается или у [плавного завершения](/volga-docs/ru/reliability-observability/graceful-shutdown.html#таимаут-завершения) истекает таймаут и соединение закрывается.

Только что начавшаяся остановка его не отменяет, поскольку запросы в обработке всё ещё получают ответ; обработчик, который должен сворачиваться вместе с сервером, принимает [`ShutdownHandle`](/volga-docs/ru/reliability-observability/graceful-shutdown.html#завершение-долгих-ответов).

Когда запрос получил ответ, его токен остаётся за соединением: переданная с ним работа идёт, пока соединение не оборвётся или не закроется по таймауту завершения. За телом потокового ответа никто не следит. Когда его клиент уходит, тело уничтожается, и тот, кто его наполняет, узнаёт об этом через само тело: поток, построенный в ответе, останавливается вместе с ним, а задача, которая пишет в канал, видит, что канал закрыт.

Токен важнее всего для работы, которая переживает обработчик: запущенной им задачи или тела [`blocking`](/volga-docs/ru/advanced-patterns/blocking.html#отмена), проверяющего `is_cancelled()` по ходу работы. Middleware и обработчик одного запроса получают один и тот же токен, а запрос, который его не берёт, токен не создаёт. Отмена токена из обработчика оповещает его клоны и ничего не закрывает.

[Здесь](https://docs.rs/tokio-util/latest/tokio_util/sync/struct.CancellationToken.html) вы можете найти дополнительную информацию о `CancellationToken`.
