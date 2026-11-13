# Version 3.0
* [ ] Embrace latest web API innovations
  * [x] Transition HTTP connectivity from Jetty to Netty
  * [x] Add support for Server-Sent Events
  * [x] Add support for WebSocket, MCP, gRPC, Smithy, GraphQL
  * [ ] HTTPS virtual hosting via SNI
  * [ ] Add support for HTTP QUERY method
  * [ ] Add support for OpenAPI Spec 3.2 (with Jackson 3)
  * [ ] Integrate with [Swagger Codegen](https://swagger.io/tools/swagger-codegen/) to generate Restlet code
  * [ ] Improve HTTP client resiliency ([see post](https://blog.gaborkoos.com/posts/2026-10-04-I-Tested-11-Http-Resilience-Libraries/))
* [ ] Embrace latest Java innovations
  * [x] Upgrade Java to version 25 LTS
  * [x] Virtual threads for improved scalability
  * [x] Jackson 3.0 upgrade, aligned with Spring Framework
* [ ] Evolve Restlet API
  * [ ] Remove reliance on configuration properties and service loader pattern for deterministic Java configuration (bridge new api/old  api)
  * [ ] Limit reliance on dynamic class loader to facilitate native compilation
  * [x] Enhance support of Cookie RFC 6265
* [ ] Optimize for AI and cloud native
  * [x] Enable AI use cases via MCP
  * [ ] Support OpenTelemetry
* [ ] Reboot web site and documentation
  * [ ] Transition website from restlet.talend.com to restlet.github.io then to restlet.org
  * [ ] Brand new website and documentation
  * [ ] Further embrace GitHub for project management

## 3.0 Milestone 2 (in progress)
* [x] Upgrade Java to version 25 LTS
* [x] Virtual threads for improved scalability
* [x] Jackson 3.0 upgrade, aligned with Spring Framework
* [x] Transition HTTP connectivity from Jetty to Netty
* [x] Add support for Server-Sent Events
* [x] Add support for WebSocket
* [x] Add support for MCP
* [x] Add support for gRPC
* [x] Add support for Smithy
* [x] Add support for GraphQL
* [x] Support SOCKS5 proxies
* [x] Support proxy credentials with the CONNECT request of HTTPS tunnels
* [x] Add Template.MODE_STARTS_WITH_SEGMENT matching mode
* [x] Enhance support of Cookie RFC 6265
* [ ] ...
