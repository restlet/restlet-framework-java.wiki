# Google Summer of Code 2015

The Restlet Framework is looking forward to participating to the Google Summer of Code 2015 program, to allow students to join the world of Open Source, to have them participate in the API ecosystem that Restlet Framework is a pioneer of.

## About the Restlet Framework

Restlet Framework is the most widely used open source solution for Java developers who want to create and use APIs.

Restlet Framework helps Java developers build better web APIs that follow the REST architecture style. Adopted and supported by a large community of Java developers, Restlet Framework benefits from numerous resources available all over the Internet. Fully open source, it is freely downloadable and can be used under the terms of the Apache Software License.

## About this page

This page lists a few projects that students could be participating to.
The projects below are about new features or enhancements to the Restlet Framework, based on the the [Roadmap for Restlet Framework 3.0](https://github.com/restlet/restlet-framework-java/wiki/Road-map-of-version-3.0).

# Ideas of projects

## Websocket and Server-Sent Events support

For more reactivity on the web client side, we want to support Server-Sent Events representations (long running, SSE media type), as well as the WebSocket protocol, in a REST-compatible way by reusing ServerResource, with compatibility with SockJS and Socket.io clients.

## HTTP/2 support

With HTTP/2 recently [announced for finalization](https://www.mnot.net/blog/2015/02/18/http2), we're looking forward to supporting this new protocol in the Restlet Framework. This project would involve extending the Restlet APIs accordingly to support the protocol, using Netty and/or Jetty as underlying connectors.

## Transparent HTTP PATCH support

For streamlining the bandwidth and increasing the throughput, investigate transparent support for HTTP PATCH, with applying both JSON and XML patch and diff over the resources.

## Client cache service

In order to avoid useless round-trips to the API, we can develop a client cache service that would cache results, honor HTTP 1.1 revalidation, ETag information.

## Fluent APIs

More and more APIs of frameworks and libraries are relying on the "builder" or "fluent interface" pattern, so as to be able to chain method calls, to make the code more concise and readable. The goal of this project would be to propose fluent APIs for the framework following those principles.

# More about the Restlet Framework

Restlet Framework helps Java developers build better web APIs that follow the REST architecture style. Adopted and supported by a large community of Java developers, Restlet Framework benefits from numerous resources available all over the Internet. Fully open source, it is freely downloadable and can be used under the terms of the Apache Software License. 

Thanks to Restlet Framework’s powerful routing and filtering capabilities, unified client and server Java API, developers can build secure and scalable RESTful web APIs. It is available for all major platforms (Java SE/EE, Google AppEngine, OSGi, GWT, Android) and offers numerous extensions to fit the needs of all developers. 

APIs built using Restlet Framework can be deployed on any platform but close integration with APISpark, the leading Platform-as-a-Service dedicated to web APIs, enables developers to save time in documenting and creating SDKs for their APIs, while maintaining the flexibility of working with the framework.