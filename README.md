# Trellis

A small web framework for [Meadow](https://github.com/meadow-lang/meadow). A
handler is a function from a request to a response, and middleware is a
function from a handler to a handler: a router is one, the server takes one,
and everything between them is composed with `|>`.

```meadow
use Trellis
use Std.Json as J

fun hello (r : Request) =
  text 200 "hello, ${need (text 400 "who?\n") (param "name" r)}\n"

fun user (r : Request) =
  json 200 (J.jObject [("id", J.jInt (need (status 400) (paramInt "id" r)))])

fun main () =
  let app =
    router [
      get "/hello/:name" hello,
      group "/api" [get "/users/:id:int" user],
      get "/*" (serveDir "public")
    ]
  in
  match serve defaults (app |> recover |> securityHeaders |> logRequests) with
  | Err why -> println "cannot serve: ${why}"
  | Ok _ -> ()
```

## Routing

`router` takes routes, tries them in order, and the first whose method and
pattern fit answers. A pattern's segments are words, `:name` (any one segment,
decoded), `:name:int` (a whole number, or the route does not fit) and a last
`*` (the rest of the path). `group "/api" [...]` puts routes under a prefix,
which may capture too. A path that fits no route is `404`; one that fits a
route of another method is `405 Method Not Allowed` with an `Allow` header. A
`GET` route answers `HEAD` with the same headers, its length among them, and no
body.

## Requests and responses

`param`, `paramInt`, `queryParam`, `queryAll`, `header` (whatever its case),
`cookie`, `form`, `formField` and `jsonBody` read a request; each answers a
`Maybe` or a `Result`, and `jsonBody`'s errors say what was wrong in words a
client can be shown. A handler that cannot go on answers early with `stop`,
or with `need` and `needOk`, which take a `Maybe` or a `Result` and what to
answer when it is empty.

`text`, `html`, `json`, `bytes`, `status`, `redirect`, `stream`,
`withHeader`, `setHeader` and `setCookie` make and change a response.
`serveDir root` answers a `*` route with the files under `root`, typed by
their extension.

## Middleware

| | |
|---|---|
| `logRequests` | a line per request: method, path (not the query), status, time |
| `timing` | a `Server-Timing` header |
| `recover` | what a handler raises (`Std.Exn`) is a `500`, logged and not sent |
| `isolate` | a handler on a thread of its own, so that even a failure no handler catches (a division by zero) is a `500` |
| `cors config` | CORS preflights and headers, for the origins `config` lets in |
| `securityHeaders` | `nosniff`, `X-Frame-Options`, a `Content-Security-Policy`, `Referrer-Policy` |
| `limitBody n` | `413` for a body over `n` bytes, for a server other than Trellis's |

## Effects and state

A handler's type says what it does: `Request -> Response ! { Store | e }` is a
handler that uses an effect, `Store`, of the application's own. Something
between the router and the server handles it, as middleware would, and the
handlers never learn how. `examples/Notes` keeps its notes in a `TVar`, which
every connection's thread shares, behind such an effect:

```meadow
effect Store { allNotes : () -> [Note], addNote : String -> Note }

fun list (r : Request) = json 200 (J.jArray (V.map noteJson (allNotes ())))

fun withStore (db : TVar Db) (h : Request -> Response ! { Store, Thread | e })
    : Request -> Response ! { Thread | e } =
  \(req : Request) ->
    handle h req with {
      allNotes u k -> k (atomically (\() -> (readTVar db).notes)),
      addNote words k -> k (atomically (\() -> adding db words)),
    }
```

Since a handler is a function, a test calls it, with no socket:
`app (request "GET" "/api/notes")`. `examples/Notes` has such tests; run it
with `cd examples/Notes && meadow run` and open `http://127.0.0.1:8080/`.

## The server and its limits

`serve config handler` speaks HTTP/1.1 over `Std.Net`, each connection on a
green thread of its own. `defaults` listens on `127.0.0.1:8080` and takes a
body of up to 1 MiB and a head of up to 32 KiB:

```meadow
serve { defaults | host = "0.0.0.0", port = 3000, maxBody = 65536 } app
```

A body's size is checked before it is read: a `Content-Length` over `maxBody`
is answered `413` and not read, and a chunked body is read only that far. A
request whose length could be read two ways -- `Content-Length` and
`Transfer-Encoding` both, two lengths, a length with a sign -- is refused, as
is a header folded onto the line before or with a space before its colon:
these are what request smuggling is made of. `asHttp` adapts a handler to
`Std.Http.serve` and `serveTls`, which read a body whole first.

## Safety

- **Headers.** A response is checked before it is sent. A header whose name
  is not a token, or whose value holds a CR, an LF, a NUL or another control
  character, is never written: the response is logged and answered `500`
  instead. `Content-Length` and `Transfer-Encoding` are the server's to say,
  so a handler cannot describe its body wrongly.
- **Cookies.** `setCookie` percent-encodes a cookie's name and value, and
  escapes `;` and control characters in its path and domain, so whatever they
  hold, the header is one cookie with the attributes it was given.
  `newCookie` makes one `HttpOnly` and `SameSite=Lax`, for the whole site.
- **Files.** `serveDir` refuses `..` and `.` segments, after decoding (so
  `%2e%2e` too), absolute paths, backslashes, colons, NULs and other control
  characters, and any name beginning with a dot. It cannot see symbolic links:
  keep none in the directory it serves.
- **Logs.** What a client sent is logged with its control characters as `?`,
  so it cannot forge a line.

## What it does not do yet

- Files are read whole: `Std.Fs` cannot read part of one, so there are no
  ranges, and a large file is held in memory while it is sent.
- No limit on how many connections are open at once, and the read timeout is
  per read, so a client sending a byte at a time can hold a connection for a
  long while.
- No TLS of its own: use `asHttp` with `Std.Http.serveTls`.
- A stream to an HTTP/1.0 client is still sent chunked.
- No multipart forms, sessions, templates or WebSockets.

## AI disclosure

Trellis is written with AI coding agents: Anthropic's Claude, through Claude
Code. Most of the code, the tests, the documentation and the commit messages in
this repository were written by an agent, under the direction of the project's
author, who decides the design and what goes in. Read it, and rely on it, with
that in mind.

## Install

```sh
meadow add meadow-lang/Trellis
```

## Licence

BSD 3-Clause: see [LICENSE](LICENSE).
