# Version 2.6

## Objectives
* Ensure Long Term Support including key dependencies
* Reduce heritage scope to maintain
* Facilitate community contributions

## Key Results
* [ ] Upgrade to [Java 17 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
* [ ] Upgrade to Jakarta EE 9, Jetty 12 and Spring 6.1 and GWT 2.12
* [ ] Move examples to dedicated repository easier to clone for users
* [ ] Refactoring unit tests to follow Maven organization (test in each module)

## RC1 (early January)
* [ ] Update version numbers in Engine class
* [ ] Move from javax.* to jakarta.* packages
* [ ] Upgrade to Jetty 12 and rely on standalone core API only (see [this issue](https://github.com/restlet/restlet-framework-java/issues/1396))
* [ ] Upgrade to Spring 6.1 (Jakarta Servlet)
* [ ] Move from javax.* to jakarta.* packages
* [ ] Upgrade to GWT 2.12 (Jakarta Servlet)
* [ ] Port changes on Qlik’s internal branch back to the OSS code base
* [ ] Remove deprecated NIO, WebDAV, SDC, SIP support
* [ ] Remove deprecated Apache FileUpload, GAE, Apache HTTP Client, OSGi and RDF extensions
* [ ] Deprecate code for removal in V3.0
  * [ ] GWT edition
  * [ ] Atom, GWT, JAXB, OData, Servlet extensions
* [ ] Deliver 2.6 RC1 to Maven Central

## GA (end of January)
* [ ] Upgrade documentation
* [ ] Deliver 2.6.0 to Maven Central

# Version 2.7

## Objectives
* Reboot user documentation
* Embrace latest HTTP innovations
* Act as a bridge from versions 2.6 to 3.0

## Key results
* Embrace latest HTTP innovations
  * HTTP/2 and HTTP/3 support, server-side and client-side
* Embrace latest OAS innovations
  * Retrofit previous Swagger extension
  * OAS 3.1 support with dynamic code-first descriptions
  * Integrate with Swagger Cogegen to generate Restlet code
* Remove features deprecated in 2.6
  * GWT edition
  * Extensions Atom, GWT, JAXB, OData and Servlet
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
* Embrace latest web API innovations
  * REST & Protobuf converter as alternative to gRPC
* Embrace latest Java innovations
  * Upgrade from Java 17 to Java 25
  * GraalVM for reduced startup time
  * Virtual threads for improved scalability
  * HTTPS virtual hosting via SNI
* Reboot user documentation
  * Brand new website
  * Further embrace GitHub for project management
