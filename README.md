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
pattern fit answers. A pattern's segments are words, `:name` (any one
non-empty segment, decoded), `:name:int` and a last `*` (the rest of the
path). `group "/api" [...]` puts routes under a prefix, which may capture too.
A path that fits no route is `404`; one that fits a route of another method is
`405 Method Not Allowed` with an `Allow` header. A `GET` route answers `HEAD`:
the server sends the same headers, the body's length among them, and no body.

A number is written one way: `:id:int` and `paramInt` take digits with an
optional `-`, no leading zeros, no `-0`, no `+`, and at most eighteen digits,
so the value always fits an `Int`. `:id:int` checks the segment as it was
sent, so `%31` does not match either.

## Requests and responses

`param`, `paramInt`, `queryParam`, `queryAll`, `header` (whatever its case),
`cookie`, `form`, `formField` and `jsonBody` read a request; each answers a
`Maybe` or a `Result`, and `jsonBody`'s errors say what was wrong in words a
client can be shown. `jsonBody` refuses arrays and objects nested more than
512 deep (`jsonBodyWithin n` sets another depth), found by a scan of the
bytes before anything is parsed. A cookie's value is percent-decoded; its name
never is, so `%73=x` cannot pass for a cookie called `s`. A handler that cannot go on answers early with `stop`,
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
| `cors config` | CORS preflights and headers, for the origins `config` lets in. Apply it once, around everything; and `corsDefaults` lets any site in, so name the origins for an API that changes anything |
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
green thread of its own. `defaults` listens on `127.0.0.1:8080`; takes a body
of up to 1 MiB and a head of up to 32 KiB; waits 30 seconds for a read; gives
a request 60 seconds in all (`deadline`), from waiting for it to writing the
last byte of its answer, so a client that reads slowly is cut off too; and
answers 1024 connections at once (`maxConnections`), the next waiting to be
accepted. The deadline is the whole server's: serve a stream meant to run long
(server-sent events, a large download) from a second `serve` on a port of its
own, with `deadline = 0` and a `maxConnections` of its own.

```meadow
serve { defaults | host = "0.0.0.0", port = 3000, maxBody = 65536 } app
```

A body's size is checked before it is read: a `Content-Length` over `maxBody`
is answered `413` and not read, and a chunked body is read only that far. A
request whose length could be read two ways -- `Content-Length` and
`Transfer-Encoding` both, two lengths, a length with a sign -- is refused, as
is a header folded onto the line before or with a space before its colon:
these are what request smuggling is made of. So is a chunk's size line that is
not RFC 9112's, a trailer field that is not a header, `Transfer-Encoding` from
an HTTP/1.0 client, a control character in the target, and an HTTP/1.1 request
without exactly one well-formed `Host` (`host[:port]`, IPv6 in brackets, a port
up to 65535), or any request with two. A target may also be a whole URL
(`http://host/a?b`), whose authority is then the `Host` the handler sees; one
with a user in it, and a `#` anywhere in a target, are refused. A stream to an
HTTP/1.0 client is written as it comes and ends with the connection; it stops
when the client goes. `asHttp` adapts a handler to `Std.Http.serve` and
`serveTls`, which read a body whole first.

A handler that fails -- a division by zero, a pattern no case matched -- ends
its connection with no answer, and the server logs that it did; wrap the
handler in `isolate` to answer `500` instead.

**On Silo**, Meadow's LLVM runtime, `recover` stacked under `logRequests` or
`timing` brings the process down just after it answers a raise with its
`500`, and later connections are refused. This is a bug in Silo, being fixed
there; Glade, the default runtime, is not affected. Until the fix is in a
release, on Silo leave `logRequests` and `timing` out of a stack that has
`recover`. CI runs the test for it on Silo in a step allowed to fail.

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
  characters, and any name beginning with a dot. For Windows it also refuses
  a `~` anywhere (short names: `ENV~1` is `.env`), a name ending in a dot or
  a space (`index.html.` is `index.html`), and device names (`CON`,
  `nul.txt`, `con .txt`, `COM¹`), taking a name's part before its first dot,
without trailing spaces and dots, as Windows does. Names are matched as the file system matches them, so on
  Windows and macOS `INDEX.HTML` is `index.html`: nothing hidden is reached
  that way, but two URLs can name one file. It cannot see symbolic links:
  keep none in the directory it serves.
- **Logs.** What a client sent is logged with its control characters as `?`,
  so it cannot forge a line.

## What it does not do yet

- Files are read whole: `Std.Fs` cannot read part of one, so there are no
  ranges, and a large file is held in memory while it is sent.
- A connection's deadline is kept by cancelling its thread from a watchdog,
  as `Std.Net` has no timeout for a write: it ends the connection, not just
  the write. There is no deadline per route.
- `asHttp` gathers a stream whole for `Std.Http`, up to 16 MiB, and answers
  `500` for a longer one.
- No TLS of its own: use `asHttp` with `Std.Http.serveTls`.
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
