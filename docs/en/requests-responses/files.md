# Working with Files

Volga provides robust functionality for handling file operations such as downloading and uploading files within your Web Applications.

## Downloading Files
Volga's [`file!`](https://docs.rs/volga/latest/volga/macro.file.html) macro facilitates file downloads by sending files to clients. This function requires the file name and an opened file stream.

### Using the `file!` macro
The `file!` macro provides a short syntax for initiating file downloads:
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
You can check out the full example of file downloading [here](https://github.com/RomanEmreis/volga/blob/main/examples/file_download/src/main.rs).

`file!` takes the name as a `&str` or an owned `String`. The name sets `Content-Type`, guessed from its extension, and `Content-Disposition: attachment`, which tells the browser what to save the file as. The name may come from the request: the header is built per RFC 6266 and RFC 8187, so a `"` or `\` in the name is escaped and cannot add parameters of its own, a non-ASCII name reaches the client intact in `filename*`, and control characters are replaced by `_`.

### Ranges

Given a [`RangeRequest`](https://docs.rs/volga/latest/volga/http/range/struct.RangeRequest.html) after the file, `file!` answers with the part of the file the request asks for, so a download can resume where it stopped:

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

* **One range** is answered `206` with a `Content-Range`, a range past the end of the file `416`, and anything else, such as no `Range`, a `HEAD` or several ranges, `200` with the whole file. The response carries `Accept-Ranges: bytes` and the `Content-Length` of what it sends.
* **`If-Range` is compared with the validators the response carries.** A client resuming a download sends the one it holds, and is sent the range only while the response carries the same: an `ETag` compared strongly, or the exact `Last-Modified`. Put one in the headers, as above, or every resumed download starts over. A strong `ETag` promises the bytes do not change under it, which fits a file published under a version.
* **Pass the file as it was opened.** It is served from its start; the seek to the range happens in the body, on its first poll.
* **What is not a regular file**, such as a pipe, is served whole and without `Accept-Ranges`.

`RangeRequest` reads `Range` and `If-Range` from a `GET`; `range.is_partial()` says whether the request asks for a part of the file, which it gets only if the file and the response allow it. The [static file server](/volga-docs/en/middleware-infrastructure/static-files.html#range-requests) answers ranges by the same rules on its own.

::: tip
This form reads the file length with a blocking `fstat` call, so it needs no `.await` and works in a synchronous handler as well.
:::

### `Content-Disposition` for Other Responses

For a download that `file!` does not cover, such as a `stream!` of a file, [`ContentDisposition::attachment()`](https://docs.rs/volga/latest/volga/headers/struct.ContentDisposition.html#method.attachment) builds the same header from any name:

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

## Uploading Files

For file uploads, Volga has [`save()`](https://docs.rs/volga/latest/volga/http/endpoints/args/file/struct.FileStream.html#method.save) and [`save_as()`](https://docs.rs/volga/latest/volga/http/endpoints/args/file/struct.FileStream.html#method.save_as) methods, that are part of the [`volga::File`](https://docs.rs/volga/latest/volga/http/endpoints/args/file/struct.FileStream.html) struct, allows you to stream the incoming file stream directly into a server-side file.

### Example of File Upload
This example demonstrates how to set up a route to handle file uploads:
```rust compile
use volga::{App, File};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // POST /upload
    app.map_post("/upload", |file: File| async move {
        file.save_as("path/to/example.txt").await // or file.save("path/to/folder").await
    });

    app.run().await
}
```

Here is the [full example](https://github.com/RomanEmreis/volga/blob/main/examples/file_upload/src/main.rs)

### Where `save()` Puts the File

`save()` names the file after the name the client sent in `Content-Disposition`. It keeps only what follows the last `/` or `\` of that name, so the file always lands in the folder you pass: `../../etc/passwd` is saved as `passwd`, and an absolute `/tmp/x` as `x`. A name with nothing usable left, such as `..` or one ending in a separator, is answered with `400 Bad Request`. A file that already has this name is not replaced: the answer is `409 Conflict`.

`save_as()` writes to the path you give it and replaces the file that is there. Don't build that path from the client's name yourself: `save_as(dir.join(name))` brings the folders of the name back. [`File::name()`](https://docs.rs/volga/latest/volga/http/endpoints/args/file/struct.FileStream.html#method.name) returns the name as sent.

### When an Upload Fails

The body is written to a temporary file in the same folder, which is moved to its final name once the whole body has arrived. An upload that fails, because the client disconnects or the body is over the limit, leaves no partial file, and the file that `save_as()` was to replace stays as it was.

* The application needs permission to create files in the folder, even to replace a file that exists.
* `save_as()` puts a new file in place of the old one. The permissions of the old file are not kept, and a symbolic link is replaced itself, not the file it points to.
* If the process is killed during an upload, the temporary file stays in the folder. Its name starts with `.tmp`.

## Multipart uploading
In case, if you need to upload multiple files, you can leverage a multipart file uploading. It's a separate feature  and if you're not using the `full` feature set it can be explicitly enabled in your `Cargo.toml`:
```toml
[dependencies]
volga = { version = "0.18", features = ["multipart"] }
```
### Example of Multipart file uploading
This example demonstrates how to upload multiple files:
```rust compile
use volga::{App, Multipart};

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut app = App::new();

    // POST /upload
    app.map_post("/upload", |files: Multipart| async move {
        // Saves all the files to the specified folder
        files.save_all("path/to/folder").await
    });

    app.run().await
}
```

If you need more control or do some job per each file you can use the [`next_field()`](https://docs.rs/volga/latest/volga/http/endpoints/args/multipart/struct.Multipart.html#method.next_field) method:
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
            // do something...

            field.save(path).await?;
        }
        ok!("Files have been uploaded!")
    });

    app.run().await
}
```

`field.save()` and `save_all()` follow the rules of [`save()`](#where-save-puts-the-file): the last part of the name the client sent, and `409` if the file exists.

* `save_all()` saves the fields that have a file name and skips the others, such as text fields. It stops at the first file it cannot save, and the files saved before it stay.
* `field.save()` saves a field without a file name under the name of the field. Check `field.file_name()` first if the form has text fields too.

More robust examples you can find [here](https://github.com/RomanEmreis/volga/blob/main/examples/multipart/src/main.rs)
