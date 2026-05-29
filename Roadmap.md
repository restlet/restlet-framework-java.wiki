# Version 2.7

## Objectives & Key Results
* Reduce scope and modernize towards version 3.0
  * [x] Remove features deprecated in 2.6
    * [x] Extensions Atom, Guice, GWT, JAXB, OData and Servlet
    * [x] Edition GWT
    * [x] Internal HTTP client and server to rely only on Jetty
  * [ ] Modernize the code base using latest Java language features
    * [x] Upgrade to [Java 21 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
    * [ ] Increase the unit test coverage
* [ ] Embrace latest OAS innovations
  * [x] OAS 3.1 support with dynamic code-first descriptions
  * [ ] Integrate with [Swagger Codegen](https://swagger.io/tools/swagger-codegen/) to generate Restlet code
* [ ] Simplify user documentation
  * [ ] Remove notion of edition for navigation

## 2.7.0 Milestone 3 (May '26)
* [x] OAS 3.1 extension
* [ ] Update version numbers in Engine class
* [ ] Update change log (version + date)
* [ ] Deliver 2.7.0-m3 to Maven Central

## 2.7.0 Release Candidate 1 (June '26)
* [ ] Simplify user documentation
  * [ ] Remove notion of edition for navigation
* [ ] Increase the unit test coverage
* [ ] Update version numbers in Engine class
* [ ] Update change log (version + date)
* [ ] Deliver 2.7.0-rc1 to Maven Central

# Version 2.8
* [ ] Integrate with [Swagger Codegen](https://swagger.io/tools/swagger-codegen/) to generate Restlet code
* [ ] Bridge from version 2.7 to version 3.0
  * Retrofit as much as possible Restlet API changes from version 3.0
* [ ] Upgrade to [Java 25 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)

# Version 3.0

## Objectives & Key Results
* Embrace latest API innovations
  * Asynchronous APIs, incl. Webhooks
  * Enable AI use cases via MCP, A2A, etc.
  * Explore moving from Jetty to Netty
* Embrace latest Java innovations
  * GraalVM for reduced startup time
  * Virtual threads for improved scalability
  * HTTPS virtual hosting via SNI
* Reboot web site and documentation
  * Transition website from restlet.talend.com to restlet.org
  * Brand new website and documentation
  * Further embrace GitHub for project management
