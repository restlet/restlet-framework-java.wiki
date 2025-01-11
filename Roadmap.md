# Version 2.6

## Objectives
* Ensure Long Term Support including key dependencies
* Embrace latest HTTP innovations
* Facilitate maintenance and community contributions

## Key Results
* [ ] Upgrade to [Java 17 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
* [ ] Upgrade to Jakarta EE 9, Jetty 12 and Spring 6.1 and GWT 2.12
* [ ] Support HTTP/2 and HTTP/3, server-side and client-side, via Jetty
* [ ] Support multipart representations, server-side and client-side, via Jetty
* [ ] Move examples to dedicated repository easier to clone for users
* [ ] Refactoring unit tests to follow Maven organization (test in each module)

## RC1 (mid-January)
* [ ] Update version numbers in Engine class
* [ ] Move from javax.* to jakarta.* packages
* [ ] Upgrade to Jetty 12 and rely on standalone core API only (see [this issue](https://github.com/restlet/restlet-framework-java/issues/1396))
* [ ] Upgrade to Spring 6.1 (Jakarta Servlet)
* [ ] Move from javax.* to jakarta.* packages
* [ ] Upgrade to GWT 2.12 (Jakarta Servlet)
* [ ] Port changes on Qlik’s internal branch back to the OSS code base
* [ ] Remove deprecated NIO, WebDAV, SDC, SIP support
* [ ] Remove deprecated Apache FileUpload, GAE, Apache HTTP Client, OSGi and RDF extensions
* [ ] Deprecate code for removal in V2.7
  * [ ] GWT edition
  * [ ] Atom, GWT, JAXB, OData, Servlet extensions
* [ ] Deliver 2.6 RC1 to Maven Central

## GA (end of January)
* [ ] Upgrade documentation
* [ ] Deliver 2.6.0 to Maven Central

# Version 2.7

## Objectives
* Bridge from version 2.6 to version 3.0
* Embrace latest OAS innovations
* Simplify user documentation

## Key results
* Bridge from version 2.6 to version 3.0
  * Remove features deprecated in 2.6
    * Edition GWT
    * Extensions Atom, GWT, JAXB, OData and Servlet
  * Upgrade to [Java 21 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
  * Retrofit as much as possible Restlet API changes from version 3.0
* Embrace latest OAS innovations
  * OAS 3.1 support with dynamic code-first descriptions
    * Retrofit previous Swagger extension
  * Integrate with [Swagger Codegen](https://swagger.io/tools/swagger-codegen/) to generate Restlet code
    * Organize OSS contribution
* Simplify user documentation
  * Remove notion of edition for navigation

# Version 3.0

## Objectives
* Enable [MACH principles](https://machalliance.org/mach-principles)
* Embrace latest Java innovations
* Reboot web site and documentation

## Key results
* Enable [MACH architecture](https://macharchitecture.com/)
  * Embrace Microservices, API-first, Cloud-native, Headless
  * Support deployments to Kubernetes with Istio and Knative
  * REST & Protobuf converter as alternative to gRPC
* Embrace latest Java innovations
  * Upgrade to [Java 25 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
  * GraalVM for reduced startup time
  * Virtual threads for improved scalability
  * HTTPS virtual hosting via SNI
* Reboot web site and documentation
  * Brand new website on https://restlet.org
  * Further embrace GitHub for project management
