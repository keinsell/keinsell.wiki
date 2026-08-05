<!-- Promise me: You will write this particular post in a way it would be officially ready for publication and you will put everything to transfer as much knowledge as you potentially can, stepping through everything that you find important - you didn't missed the points you had to touch at beginning, you should explain more. -->

This publication will introduce you into development process of web application with usage of Haskell programming language. I would like you to have a clue about ["How does the internet work?"](https://cs.fyi/guide/how-does-internet-work) and ["What is HTTP?"](https://www.cloudflare.com/en-gb/learning/ddos/glossary/hypertext-transfer-protocol-http/) before we will proceed into intial chapter.
## Iterative server loop

When you build a web application, something has to sit on a machine and wait for requests to arrive. At the lowest level that “something” is just a loop that repeatedly accepts a connection, handles it, and goes back to waiting. I've seen it being called an "iterative server loop" and it's the simplest shape in which server could appear.

```
create socket
bind(address, port)
listen()
while true:
    conn, client_addr = accept()
    handle(conn) # then close
```


In everyday web development you almost always reach for a higher-level library that hides the socket machinery, and for good reason: virtually nothing above the TCP layer benefits from thinking in terms of individual connections. You don’t need a detailed understanding of [how servers work with TCP sockets](https://labs.iximiuz.com/tutorials/how-servers-work-tcp-sockets), nor of how the operating system manages them - knowing which abstraction you’re working at, and what you can safely ignore, is enough. The computer takes care of everything else - whether or not you understand how, and whether that turns out well or badly.

Implementing an HTTP server in Haskell means working with the abstractions the language and its ecosystem provide for talking to the lower layers of the system. In this case we need three well-established packages from Hackage: [`Network.Socket`](https://hackage.haskell.org/package/network) (to create, bind and accept TCP sockets), [`Network.HTTP`](https://hackage.haskell.org/package/HTTP) (to parse incoming HTTP requests and send responses) and [`Network.URI`](https://hackage.haskell.org/package/network-uri) (to extract the path from URI).

Let's start out with "Hello World" application which would use `putStrLn` to display a string to you once you will run a compiled binary. I've assumed you know what [Cabal](https://www.haskell.org/cabal/) is and compilation of application binary along execution isn't a problem for you. We might start with `.cabal` package which would include dependencies.

```cabal
cabal-version:      3.0
name:               web
version:            0.1.0.0
license:            BSD-3-Clause
license-file:       LICENSE
author:             keinsell
maintainer:         keinsell@protonmail.com
build-type:         Simple
extra-doc-files:    CHANGELOG.md

common warnings
    ghc-options: -Wall

executable haskell
    import:           warnings
    main-is:          Main.hs
    build-depends:
        base ^>=4.21.0.0,
        network ^>=3.2.8.0,
        HTTP ^>=4000.4.1,
        network-uri ^>=2.6.4.2
    hs-source-dirs:   app
    default-language: Haskell2010
```

```hs
module Main (main) where
main :: IO ()
main = putStrLn "Hello World"
```

```
Hello World
```

We would like to open a TCP socket, bind it to port `8080` on all interfaces, and start listening for connections. We will still not accept any connections yet. To do this we use a few functions from [`Network.Socket`](https://hackage.haskell.org/package/network/docs/Network-Socket.html): [`socket`](https://hackage.haskell.org/package/network/docs/Network-Socket.html#v:socket) creates a new IPv4 (`AF_INET`) stream (`Stream`) socket with the default protocol; [`bind`](https://hackage.haskell.org/package/network/docs/Network-Socket.html#v:bind) attaches it to the address produced by [`tupleToHostAddress (0,0,0,0)`](https://hackage.haskell.org/package/network/docs/Network-Socket.html#v:tupleToHostAddress) (i.e. `0.0.0.0`) on port 8080; and [`listen`](https://hackage.haskell.org/package/network/docs/Network-Socket.html#v:listen) puts the socket into listening mode with a backlog of 1 to have one pending connection allowed to be kept in queue at once.

```hs
module Main (main) where

import Network.Socket
  ( Family(AF_INET)
  , SocketType(Stream)
  , SockAddr(SockAddrInet)
  , bind
  , defaultProtocol
  , listen
  , socket
  , tupleToHostAddress
  )

main :: IO ()
main = do
  lsock <- socket AF_INET Stream defaultProtocol
  bind lsock (SockAddrInet 8080 (tupleToHostAddress (0, 0, 0, 0)))
  listen lsock 1
  putStrLn "Listening on port 8080…"
  getLine >> pure ()   -- keep it alive until we press Enter
```

We have created a stream (TCP) socket for IPv4 and bound it to `0.0.0.0:8080`, when we would reach our application by `curl http://localhost:8080` the connection will hang because we never accepted it.

<!-- Paragraph below might need additional attention and rewrite into commonly understood language as what have been said there is a little overcomplicated.  -->

To accept connections we wrap [`accept`](https://hackage.haskell.org/package/network/docs/Network-Socket.html#v:accept) (from [`Network.Socket`](https://hackage.haskell.org/package/network/docs/Network-Socket.html)) in [`forever`](https://hackage.haskell.org/package/base/docs/Control-Monad.html#v:forever) (from [`Control.Monad`](https://hackage.haskell.org/package/base/docs/Control-Monad.html)). `accept` blocks until a client completes the TCP handshake and returns a fresh connected socket; the loop then handles that socket before waiting for the next one. The connected socket is lifted into the HTTP layer with [`socketConnection`](https://hackage.haskell.org/package/HTTP/docs/Network-HTTP.html#v:socketConnection) from [`Network.HTTP`](https://hackage.haskell.org/package/HTTP/docs/Network-HTTP.html). [`receiveHTTP`](https://hackage.haskell.org/package/HTTP/docs/Network-HTTP.html#v:receiveHTTP) parses the incoming request; a simple path match builds a [`Response`](https://hackage.haskell.org/package/HTTP/docs/Network-HTTP-Base.html#t:Response), which [`respondHTTP`](https://hackage.haskell.org/package/HTTP/docs/Network-HTTP.html#v:respondHTTP) sends back before [`close`](https://hackage.haskell.org/package/HTTP/docs/Network-HTTP.html#v:close) ends the connection. This is the classic sequential accept-and-serve pattern that turns a listening TCP socket into a minimal HTTP server.

```
module Main (main) where

import Control.Monad (forever)
import Network.HTTP
  ( Request(rqURI)
  , Response(..)
  , close
  , receiveHTTP
  , respondHTTP
  , socketConnection
  )
import Network.Socket
  ( Family(AF_INET)
  , SocketType(Stream)
  , SockAddr(SockAddrInet)
  , accept
  , bind
  , defaultProtocol
  , listen
  , socket
  , tupleToHostAddress
  )
import Network.URI (uriPath)

main :: IO ()
main = do
  lsock <- socket AF_INET Stream defaultProtocol
  bind lsock (SockAddrInet 8080 (tupleToHostAddress (0, 0, 0, 0)))
  listen lsock 1
  putStrLn "Listening on port 8080…"

  forever $ do
    (csock, _) <- accept lsock          -- wait for a client
    hs <- socketConnection "" 8080 csock
    req <- receiveHTTP hs

    case req of
      Left _  -> close hs
      Right r -> do
        let path = uriPath (rqURI r)
            resp
              | path == "/" = Response (2,0,0) "OK"        [] "Hello, World!\n"
              | otherwise   = Response (4,0,4) "Not Found" [] "Nothing here\n"
        respondHTTP hs resp
        close hs
```


Application begun accepting connections, and we can now use its functionality to return a simple static greeting string when the root URL is requested, and a 404 when a request can't be routed to the appropriate handler.


```
curl http://localhost:8080/          # → Hello, World!
curl http://localhost:8080/anything  # → Nothing here
```

## There's a long way ahead.

There's a lot of what we didn't touched and what have been showed up there is a drop of a water in the sea of what is left unsaid there. Before we will touch a high-level library or framework we might consider walking down at the bottom until what coming up from high-level will come to us naturally.


