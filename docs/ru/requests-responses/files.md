# Работа с файлами

Волга предоставляет мощные возможности для работы с файлами, включая скачивание и загрузку файлов в ваших веб-приложениях.

## Скачивание
Макрос [`file!`](https://docs.rs/volga/latest/volga/macro.file.html) позволяет скачивать файлы, отправляя их клиентам. Эта функция требует указания имени файла и открытого потока файла.

### Использование `file!`
Макрос `file!` предлагает удобный синтаксис для отправки файла:
```rust compile
use volga::{App, file};
use tokio::fs::File;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // GET /download
    app.map_get("/download", || async {
        let file_name = "path/to/example.txt";
        let file = File::open(file_name).await?;
        
        file!(file_name, file)
    });

    app.run().await
}
```

Вы можете посмотреть полный пример скачивания файлов [здесь](https://github.com/RomanEmreis/volga/blob/main/examples/file_download/src/main.rs).

`file!` принимает имя как `&str` или как `String`. По имени задаётся `Content-Type`, угаданный по расширению, и `Content-Disposition: attachment`, из которого браузер берёт имя сохраняемого файла. Имя может прийти из запроса: заголовок собирается по RFC 6266 и RFC 8187, поэтому `"` и `\` в имени экранируются и не могут добавить в заголовок свои параметры, имя не в ASCII доходит до клиента без искажений в `filename*`, а управляющие символы заменяются на `_`.

### Диапазоны

Если после файла передать [`RangeRequest`](https://docs.rs/volga/latest/volga/http/range/struct.RangeRequest.html), `file!` отвечает той частью файла, которую просит запрос, поэтому загрузка может продолжиться с места, где остановилась:

```rust compile
use volga::{App, RangeRequest, file, headers::ETAG};
use tokio::fs::File;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // GET /download
    app.map_get("/download", |range: RangeRequest| async move {
        let file = File::open("app-1.4.2.zip").await?;

        file!("app-1.4.2.zip", file, range; [
            (ETAG, "\"app-1.4.2\"")
        ])
    });

    app.run().await
}
```

* **На один диапазон** отвечает `206` с `Content-Range`, на диапазон за концом файла — `416`, а на всё остальное, например без `Range`, на `HEAD` или на несколько диапазонов, — `200` со всем файлом. В ответе есть `Accept-Ranges: bytes` и `Content-Length` того, что отправлено.
* **`If-Range` сравнивается с валидаторами, которые несёт ответ.** Клиент, продолжающий загрузку, присылает тот, что у него есть, и получает диапазон, только пока в ответе тот же: `ETag`, сравниваемый строго, или точный `Last-Modified`. Укажите один из них в заголовках, как выше, иначе каждая продолженная загрузка начинается заново. Сильный `ETag` обещает, что байты под ним не меняются, а это подходит файлу, опубликованному под версией.
* **Передавайте файл таким, каким он открыт.** Он отдаётся с начала; переход к диапазону происходит в теле, при первом опросе.
* **То, что не является обычным файлом**, например pipe, отдаётся целиком и без `Accept-Ranges`.

`RangeRequest` читает `Range` и `If-Range` из `GET`; `range.is_partial()` говорит, просит ли запрос часть файла, которую он получит, только если это позволяют файл и ответ. [Сервер статических файлов](/volga-docs/ru/middleware-infrastructure/static-files.html#запросы-диапазонов) сам отвечает на диапазоны по тем же правилам.

::: tip
Эта форма читает длину файла блокирующим вызовом `fstat`, поэтому ей не нужен `.await`, и она работает и в синхронном обработчике.
:::

### `Content-Disposition` для других ответов

Для скачивания, которое `file!` не покрывает, например `stream!` из файла, [`ContentDisposition::attachment()`](https://docs.rs/volga/latest/volga/headers/struct.ContentDisposition.html#method.attachment) собирает такой же заголовок из любого имени:

```rust compile
use volga::{App, HttpBody, headers::ContentDisposition, stream};
use tokio::fs::File;

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // GET /export/{name}
    app.map_get("/export/{name}", |name: String| async move {
        let file = File::open("path/to/report.csv").await?;
        let body = HttpBody::file(file);

        stream!(body.into_data_stream(); [
            ContentDisposition::attachment(&format!("{name}.csv"))
        ])
    });

    app.run().await
}
```

## Загрузка файлов
Для загрузки файлов Волга предоставляет методы [`save()`](https://docs.rs/volga/latest/volga/http/endpoints/args/file/struct.FileStream.html#method.save) и [`save_as()`](https://docs.rs/volga/latest/volga/http/endpoints/args/file/struct.FileStream.html#method.save_as), которые являются частью [`volga::File`](https://docs.rs/volga/latest/volga/http/endpoints/args/file/struct.FileStream.html). Эти методы позволяют передавать входящий поток байт непосредственно в файл на сервере, обеспечивая высокую производительность.

### Пример загрузки файла
Пример настройки маршрута для обработки загрузки файлов:
```rust compile
use volga::{App, File};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // POST /upload
    app.map_post("/upload", |file: File| async move {
        file.save_as("path/to/example.txt").await
    });

    app.run().await
}
```

Полный пример можно посмотреть [здесь](https://github.com/RomanEmreis/volga/blob/main/examples/file_upload/src/main.rs).

### Куда `save()` сохраняет файл

`save()` называет файл по имени, которое клиент прислал в `Content-Disposition`. От этого имени остаётся только то, что идёт после последнего `/` или `\`, поэтому файл всегда попадает в переданную папку: `../../etc/passwd` сохраняется как `passwd`, а абсолютный `/tmp/x` — как `x`. На имя, от которого ничего пригодного не осталось, например `..` или имя, оканчивающееся разделителем, Волга отвечает `400 Bad Request`. Файл, у которого уже есть такое имя, не заменяется: ответ — `409 Conflict`.

`save_as()` пишет по пути, который вы передали, и заменяет файл, который там есть. Не собирайте этот путь из имени клиента сами: `save_as(dir.join(name))` возвращает папки из имени обратно. [`File::name()`](https://docs.rs/volga/latest/volga/http/endpoints/args/file/struct.FileStream.html#method.name) возвращает имя в том виде, в каком оно пришло.

### Если загрузка не удалась

Тело пишется во временный файл в той же папке, а когда оно пришло целиком, файл получает своё имя. Загрузка, которая не удалась, потому что клиент отключился или тело превысило лимит, не оставляет неполного файла, а файл, который должен был заменить `save_as()`, остаётся прежним.

* Приложению нужно право создавать файлы в папке, даже чтобы заменить существующий файл.
* `save_as()` ставит на место старого файла новый. Права старого файла не сохраняются, а символическая ссылка заменяется сама, а не файл, на который она указывает.
* Если процесс принудительно завершён во время загрузки, временный файл остаётся в папке. Его имя начинается с `.tmp`.

## Загрузка нескольких файлов
В случае если вам нужно загрузить несколько файлов, вы можете использовать многокомпонентную загрузку файлов. Это отдельная фича, и если вы не используете набор фич `full`, её можно явно включить в `Cargo.toml`:
```toml
[dependencies]
volga = { version = "0.18", features = ["multipart"] }
```
### Пример загрузки нескольких файлов
Пример, демонстрирующий многокомпонентную загрузку файлов:
```rust compile
use volga::{App, Multipart};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // POST /upload
    app.map_post("/upload", |files: Multipart| async move {
        // Сохраняет все файлы в указанной папке
        files.save_all("path/to/folder").await
    });

    app.run().await
}
```

Если вам нужен больший контроль или нужно выполнить какую-то работу для каждого файла, вы можете использовать метод [`next_field()`](https://docs.rs/volga/latest/volga/http/endpoints/args/multipart/struct.Multipart.html#method.next_field):
```rust compile
use std::path::Path;
use volga::{App, Multipart, ok};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // POST /upload
    app.map_post("/upload", |mut files: Multipart| async move {
        let path = Path::new("path/to/folder");
        while let Some(field) = files.next_field().await? {
            // что-то делаем...

            field.save(path).await?;
        }
        ok!("Files have been uploaded!")
    });

    app.run().await
}
```

`field.save()` и `save_all()` следуют правилам [`save()`](#куда-save-сохраняет-фаил): имя — последняя часть присланного, а если файл существует, ответ — `409`.

* `save_all()` сохраняет поля, у которых есть имя файла, и пропускает остальные, например текстовые. Он останавливается на первом файле, который не удалось сохранить, а сохранённые до него остаются.
* `field.save()` сохраняет поле без имени файла под именем поля. Если в форме есть и текстовые поля, сначала проверьте `field.file_name()`.

Больше примеров вы можете найти [здесь](https://github.com/RomanEmreis/volga/blob/main/examples/multipart/src/main.rs)
