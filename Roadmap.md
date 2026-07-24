# Version 2.7

## Objectives & Key Results
* [x] Remove features deprecated in 2.6
  * [x] Extensions Atom, Guice, GWT, JAXB, OData and Servlet
  * [x] Edition GWT
  * [x] Internal HTTP client and server to rely only on Jetty
* [x] Modernize the code base using latest Java language features
  * [x] Upgrade to [Java 21 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
  * [x] Increase the unit test coverage
* [x] Embrace latest OAS innovations
  * [x] OAS 3.1 support with dynamic code-first descriptions
* [ ] Simplify user documentation
  * [ ] Remove notion of edition for navigation

## 2.7.0 Release Candidate 1 (July '26)
* [x] Fix security alerts
* [x] Increase the unit test coverage (60% minimum  - 80%)
* [x] Update version numbers in Engine class
* [x] Update change log (version + date)
* [x] Deliver 2.7.0-rc1 to Maven Central

## 2.7.0 GA (August '26)
* [ ] Simplify user documentation
  * [ ] Purge pages for extensions removed
  * [ ] Purge pages for editions removed
* [ ] Update version numbers in Engine class
* [ ] Update change log (version + date)
* [ ] Deliver 2.7.0 to Maven Central

# Version 3.0
* [ ] Embrace latest web API innovations
  * [ ] Transition HTTP connectivity from Jetty to Netty
  * [ ] Add support for HTTP QUERY method and OAS 3.2
  * [ ] Asynchronous APIs, incl. Webhooks
  * [ ] Enable AI use cases via MCP, A2A, etc.
  * [ ] Integrate with [Swagger Codegen](https://swagger.io/tools/swagger-codegen/) to generate Restlet code
* [ ] Embrace latest Java innovations
  * [ ] Upgrade to [Java 25 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
  * [ ] GraalVM for reduced startup time (provide reflection configuration)
  * [ ] Virtual threads for improved scalability
  * [ ] HTTPS virtual hosting via SNI
* [ ] Evolve Restlet API
  * [ ] Remove reliance on configuration properties and service loader pattern for deterministic Java configuration
  * [ ] Limit reliance on dynamic class loader to facilitate native compilation
* [ ] Reboot web site and documentation
  * [ ] Transition website from restlet.talend.com to restlet.org
  * [ ] Brand new website and documentation
  * [ ] Further embrace GitHub for project management
