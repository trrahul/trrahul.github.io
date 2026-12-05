---
layout: post
title: HTTP/2 Multiplexing
description: "How HTTP/2 carries many requests over a single connection at the same time."
date: 2026-01-09 19:08:08 +05:30
categories: [Programming]
tags: []
mermaid: true
---

When we open a web page, the browser usually makes several HTTP requests to retrieve the resources needed to display it. It may first request an HTML document and, while processing that document, discover references to stylesheets, JavaScript files, images and fonts. The application may also make additional requests to retrieve data after the page has loaded.

One of the more significant differences between HTTP/1.1 and HTTP/2 is the way these requests and their corresponding responses are transmitted over the network. To understand why HTTP/2 handles them differently, it helps to first look at how HTTP/1.1 uses a TCP connection.

## HTTP/1.1 connections

With HTTP/1.1, a client can establish a connection to a server and reuse it for subsequent requests. This avoids having to establish a new TCP connection every time the client needs to retrieve something from the server. However, if the client sends a request and waits for the response before sending another, the time taken by each request affects when the subsequent requests can be made.

HTTP/1.1 supports a mechanism called pipelining, which allows a client to send several requests without waiting for their responses. The server, however, must return the responses in the same order in which it received the requests. If the first request takes a considerable amount of time to process, the server cannot return the responses to the subsequent requests ahead of it, even if they are already available.

Browsers generally avoided pipelining and instead established several connections to the same server. A common limit was six connections per origin, which allowed the browser to retrieve several resources concurrently. Each of these connections could be reused, but establishing them initially required separate TCP handshakes and, when HTTPS was used, separate TLS handshakes.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Server

    par Connection 1
        B->>S: GET /products
        S-->>B: Product data
        B->>S: GET /categories
        S-->>B: Category data
    and Connection 2
        B->>S: GET /styles.css
        S-->>B: Stylesheet
        B->>S: GET /logo.png
        S-->>B: Image
    end
```

Having several connections reduces the effect of a slow response because requests made through the other connections can continue independently. However, the number of requests that can be handled concurrently in this manner depends on the number of connections available to the client.

## How HTTP/2 uses streams

HTTP/2 allows several requests and their corresponding responses to be transmitted concurrently over the same connection. This is accomplished by dividing HTTP messages into smaller units called frames. Rather than transmitting the entirety of one response before starting another, the server can transmit a portion of one response, followed by a portion of another.

Each request and its associated response belong to a logical stream within the connection. Frames carry a stream identifier that allows the receiving side to determine which stream they belong to. Client-initiated streams use odd-numbered identifiers, so the first three requests might be assigned the identifiers 1, 3 and 5.

Suppose the client makes three requests to retrieve a list of products, a list of categories and an image. The server might begin returning the product data, temporarily switch to transmitting the category data, and then continue transmitting the remaining product data. The client uses the stream identifiers to associate each portion of the received data with the appropriate request.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: HEADERS (Stream 1, GET /products)
    C->>S: HEADERS (Stream 3, GET /categories)

    S-->>C: HEADERS (Stream 1)
    S-->>C: DATA (Stream 1)
    S-->>C: HEADERS (Stream 3)
    S-->>C: DATA (Stream 3, END_STREAM)
    S-->>C: DATA (Stream 1)
    S-->>C: DATA (Stream 1, END_STREAM)
```

In this example, the response containing the categories is completed before the response containing the products, even though the request for the products was made first. There is no need for the server to finish transmitting the first response before it can begin transmitting the second.

This is what is meant by multiplexing in HTTP/2. The client and server can maintain several independent HTTP exchanges while transmitting their data over the same TCP connection. There are limits to the number of streams that can be active concurrently, but those limits no longer depend directly on the number of TCP connections established by the client.

{% include diagram.html name="http2-stream-multiplexing"
   alt="HTTP/2 stream multiplexing across one TCP connection"
   caption="Three logical requests share a single TCP connection. The framing layer splits each into HEADERS and DATA frames, tags them with a stream id, and interleaves them on the wire. The server reassembles per-stream by id." %}

## Frames and header compression

HTTP/2 uses a binary framing format to represent HTTP messages. A frame contains information about its length, type, flags and the stream to which it belongs. There are several types of frames, some of which carry parts of HTTP messages, while others are used to manage the connection and its streams.

The two types we are primarily concerned with here are `HEADERS` and `DATA`. A `HEADERS` frame begins a compressed block of HTTP fields, which may continue into additional frames if necessary. `DATA` frames carry the contents of the message body.

Unlike HTTP/1.1, HTTP/2 does not represent the beginning of a request as a textual request line such as:

```http
GET /products HTTP/1.1
```

Instead, the corresponding information is represented using pseudo-headers. The following is a simplified representation of the decoded headers for an HTTP/2 request.

```http
:method: GET
:scheme: https
:authority: example.com
:path: /products
accept: application/json
```

These headers are encoded using a compression format called HPACK. One of the reasons for compressing headers is that successive requests to the same server often contain many of the same fields and values. For example, a browser may repeatedly send the same user agent, accepted content types and language preferences.

HPACK maintains a predefined table of common header fields as well as a dynamic table that can be updated as messages are exchanged. Where an appropriate entry exists, the sender can refer to it by an index rather than transmitting the entire field again. Both sides maintain the information needed to interpret these references. HPACK also supports other forms of encoding, including Huffman coding of strings.

The compression mechanism is described in more detail in [RFC 7541](https://www.rfc-editor.org/rfc/rfc7541.html).

## Where multiplexing happens

It is useful to distinguish between an HTTP/2 stream and the TCP connection over which its frames are transmitted. Although HTTP/2 allows us to have several logical streams, the underlying TCP connection still provides a single ordered sequence of bytes. TCP does not know which of those bytes belong to a particular HTTP request or response.

When a browser communicates with a server using HTTP/2 over TLS, the relationship between the protocols can be represented as follows:

```mermaid
flowchart TB
    subgraph Application
        A["GET /products"]
        B["GET /categories"]
        C["GET /image.png"]
    end

    A --> M["HTTP/2 framing and multiplexing"]
    B --> M
    C --> M

    M --> TLS["TLS"]
    TLS --> TCP["TCP"]
    TCP --> IP["IP"]
```

The HTTP/2 implementation converts the outgoing messages into frames and determines the order in which those frames will be transmitted. TLS encrypts the resulting data, and TCP is responsible for delivering it reliably and in order to the other end of the connection. The receiving HTTP/2 implementation then interprets the frames and associates them with their respective streams.

From the perspective of an application built using a framework such as ASP.NET Core, much of this happens without the application having to do anything differently. An HTTP endpoint still receives a request and produces a response. The web server is responsible for representing that response in the format required by the version of HTTP being used.

### Head-of-line blocking

Although HTTP/2 removes the requirement for HTTP responses to be transmitted sequentially, there is still a limitation imposed by TCP.

Suppose a server transmits frames belonging to three different HTTP/2 streams in the following order:

```text
Stream 1 | Stream 3 | Stream 5 | Stream 1 | Stream 3
```

If a TCP segment containing some of the data from stream 3 is lost, the receiver may still receive the subsequent segments. However, TCP cannot deliver the later bytes to the receiving application until the missing data has been recovered. This is necessary because TCP provides an ordered sequence of bytes rather than a collection of independently deliverable messages.

Consequently, the HTTP/2 implementation may be unable to continue processing data belonging to streams 1 and 5, even though the missing data belonged to stream 3. This is known as head-of-line blocking at the transport layer.

HTTP/3 addresses this problem by using QUIC instead of TCP. QUIC provides its own streams, which can be delivered independently of one another. If data belonging to one stream is lost, data belonging to another stream can still be delivered to the application without waiting for the missing data to be recovered.

This does not mean that packet loss has no effect on the other streams. They still share network capacity and congestion control, and missing data can still delay subsequent data within the affected stream. What QUIC removes is the requirement to deliver all streams through a single ordered sequence of bytes.

## The cost of establishing connections

Another advantage of using fewer connections is that we can reduce the work involved in establishing them. A conventional TCP connection requires a handshake before data can be exchanged, and when TLS is used, the client and server also need to negotiate the security parameters for the connection.

An ordinary TLS 1.3 handshake generally requires one additional network round trip after the TCP connection has been established. Older versions of TLS and other handshake configurations may have different costs.

If a browser establishes six separate HTTPS connections to a server, each connection requires its own initialisation. HTTP/2 allows the browser to establish a connection and use it for several concurrent requests instead.

It is worth noting that browsers can establish multiple connections in parallel, so six handshakes do not necessarily mean six times the latency. HTTP/1.1 also supports persistent connections, which means that the initial cost can be shared across several requests. The difference is that HTTP/2 allows concurrent exchanges to benefit from the same connection as well.

This becomes particularly useful when the latency between the client and server is high, or when connections would otherwise be established to handle relatively small amounts of data.

### TCP slow start

There is another aspect of connection establishment that I find interesting. Even after a TCP connection has been established, the sender does not necessarily begin transmitting data at the maximum rate supported by the network.

TCP uses a congestion window to control how much unacknowledged data can be transmitted. At the beginning of a connection, the sender has relatively little information about the amount of traffic that the network can accommodate. It therefore starts with a limited congestion window and increases it as acknowledgements arrive.

An initial congestion window of ten TCP segments is common. Assuming a maximum segment size of 1,460 bytes, this corresponds to approximately 14.6 KB of data. During slow start, the congestion window can grow rapidly as the receiver acknowledges the transmitted data.

Under ideal conditions, the growth might look approximately like this:

| Round trip           | Congestion window |
| :------------------- | ----------------: |
| Initial transmission |           14.6 KB |
| After 1 RTT          |           29.2 KB |
| After 2 RTTs         |           58.4 KB |
| After 3 RTTs         |          116.8 KB |
| After 4 RTTs         |          233.6 KB |

On a connection with a round-trip time of 150 milliseconds, four round trips would take approximately 600 milliseconds. The actual growth depends on the congestion control algorithm, acknowledgements, packet loss and other network conditions, but the example illustrates why a newly established connection may take some time to make effective use of the available bandwidth.

When several HTTP/1.1 connections are established, each maintains its own congestion window. An HTTP/2 connection, on the other hand, allows several HTTP streams to make use of the same congestion window. If another request is made over an active connection, it may be able to benefit from capacity that TCP has already established rather than having to begin with a new connection.

This does not necessarily mean that one TCP connection will always achieve greater throughput than several connections. Multiple connections can collectively transmit more data during their initial growth and may behave differently under packet loss. The advantage of HTTP/2 is primarily that it allows concurrent HTTP exchanges to reuse the same transport connection and the resources associated with it.

[RFC 6928](https://www.rfc-editor.org/rfc/rfc6928.html) discusses the reasoning behind increasing TCP's initial congestion window to ten segments.

## Prioritising responses

Once several HTTP exchanges can share a connection, the server has to decide how to distribute the available transmission capacity among them. When loading a web page, for example, a stylesheet required to render the page may be more important than an image that appears further down the page.

The original HTTP/2 specification provided a mechanism through which clients could describe dependencies between streams and assign weights to them. These dependencies formed a tree that the server could use when deciding how to allocate transmission capacity.

In practice, this mechanism proved difficult to implement consistently. Different implementations handled priorities differently, and clients could not reliably depend on servers interpreting their preferences in the intended manner. The revised HTTP/2 specification, [RFC 9113](https://www.rfc-editor.org/rfc/rfc9113.html#section-5.3.2), deprecated this priority scheme in 2022.

[RFC 9218](https://www.rfc-editor.org/rfc/rfc9218.html) describes an alternative approach based on a simpler set of priority parameters. A client can indicate the urgency of a response and whether it benefits from being delivered incrementally. These preferences can be expressed through the `Priority` HTTP header, and both HTTP/2 and HTTP/3 provide mechanisms for updating them.

The server is not required to follow these preferences exactly, but they provide information that may help it decide which responses to transmit first when several streams are competing for the same connection.

## Server push and Early Hints

HTTP/2 also introduced a mechanism called server push, which allows a server to initiate the delivery of a resource that the client has not yet requested.

Suppose a browser requests an HTML document that references a stylesheet. Ordinarily, the browser would need to receive enough of the HTML to discover the reference before requesting the stylesheet. With server push, the server could begin transmitting the stylesheet alongside the HTML, potentially saving the time required for a subsequent request.

One difficulty with this approach is that the server may not know whether the browser already has the stylesheet in its cache. If it does, transmitting the stylesheet again would consume bandwidth that could have been used to deliver other resources. There were attempts to improve this through mechanisms that would allow clients to communicate information about their caches, but they did not achieve widespread adoption.

The performance benefits of server push proved difficult to realise consistently, and support for it was [disabled by default in Chrome 106](https://developer.chrome.com/blog/removing-push), despite the mechanism remaining part of the HTTP/2 specification.

An alternative is to use the `103 Early Hints` informational response described in [RFC 8297](https://www.rfc-editor.org/rfc/rfc8297.html). Instead of transmitting the stylesheet itself, the server informs the browser that it is likely to need the resource.

```http
HTTP/1.1 103 Early Hints
Link: </styles.css>; rel=preload; as=style
```

The browser can then determine whether it already has the resource in its cache and request it if necessary. This allows the server to provide information about resources that may be needed before it has finished preparing the final response, while leaving the decision about whether to retrieve those resources with the browser.

Despite the HTTP/1.1 representation used in the example above, Early Hints is not specific to HTTP/1.1 and can also be used with HTTP/2 and HTTP/3.

## HTTP/2 and gRPC

I originally became interested in HTTP/2 multiplexing while looking at how services communicate with one another using gRPC. Consider a shopping-cart service that exposes operations for retrieving the current basket, adding items and removing them. An application communicating with this service may have several requests in progress at the same time.

With conventional gRPC over HTTP/2, each remote procedure call is associated with an HTTP/2 stream. A client can therefore make several concurrent calls over the same connection, and the responses can be returned independently of the order in which the calls were initiated.

```mermaid
flowchart LR
    A["GetBasket"] --> M["HTTP/2 connection"]
    B["AddItem"] --> M
    C["RemoveItem"] --> M

    M -->|"Stream 1"| S["Basket service"]
    M -->|"Stream 3"| S
    M -->|"Stream 5"| S
```

The ability to transmit these requests concurrently does not establish the order in which the service will execute them. If an `AddItem` request and a `RemoveItem` request modify the same shopping cart, the application still needs to account for the possibility that the operations will be processed in a different order from the one in which they were initiated. HTTP/2 provides the mechanism for transmitting the requests, but the consistency of the shopping cart remains the responsibility of the application.

There is also a distinction worth making between HTTP/2 and Protocol Buffers, which gRPC commonly uses to encode its messages. Protocol Buffers can produce a smaller representation of structured data than JSON because the sender and receiver share a schema, allowing field names to be represented by numeric identifiers. The extent of the reduction depends on the contents of the message.

This is independent of multiplexing. HTTP/2 can carry JSON just as easily as it can carry Protocol Buffers, and an ordinary REST API can benefit from HTTP/2 without using gRPC.

What makes HTTP/2 particularly useful for gRPC is its support for streams that remain open while messages are exchanged. A gRPC method can return a sequence of messages from the server, accept a sequence of messages from the client, or allow both sides to continue sending messages within the same call.

Since the call occupies its own HTTP/2 stream, other calls can continue using the connection while this exchange takes place. A service can, for example, maintain a long-running subscription that delivers updates to a client while the same client continues making ordinary request-response calls.

The different forms of streaming are described in the [gRPC core concepts guide](https://grpc.io/docs/what-is-grpc/core-concepts/).

---

The distinction that I find most useful when trying to understand HTTP/2 is the one between a connection and a stream. HTTP/1.1 primarily achieves concurrency by establishing multiple connections, whereas HTTP/2 provides concurrency within a connection through its framing mechanism. HTTP/3 extends this further by making independent streams part of the underlying transport protocol.

Looking at these protocols in terms of where they provide concurrency also helps explain why HTTP/2 can allow a server to return responses independently while still being affected by packet loss elsewhere on the same TCP connection. Much of the motivation for HTTP/3 becomes easier to understand once we recognise that limitation.
