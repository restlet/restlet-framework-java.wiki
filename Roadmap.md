# Version 2.5

## Objectives
* Facilitate user installation
* Reduce maintenance burden
* Transition community away from 2.4

## Key Results
* Move from Ant to Maven build
* Publish snapshots to GitHub Packages
* Publish releases to Maven Central

## GA (early December)
* [x] Resolve issues with GWT edition
* [ ] Deprecate Apache HTTP Client and FileUpload extensions
  * Indicate their full replacement with Jetty extension in 2.6
* [ ] Test dynamic adaptation of handling of logs in Java SE vs EE
* [ ] Upgrade documentation
  * [ ] Refresh the hosted Javadocs (update the web site to point https://javadocs.io)
  * [x] Fix links in user guide and tutorial to prevent redirections to restlet.github.io
  * [x] Mention this [CVE](https://github.com/restlet/restlet-framework-java/security/dependabot/5) requiring to upgrade Spring and the JDK (users need to override the version of Spring in their projects)
* [ ] Deliver 2.5.0 to Maven Central

# Version 2.6

## Objectives
* Ensure Long Term Support including key dependencies
* Reduce heritage scope to maintain
* Facilitate community contributions

## Key Results
* [ ] Upgrade to [Java 17 LTS](https://www.oracle.com/java/technologies/java-se-support-roadmap.html)
* [ ] Upgrade to Jakarta EE 9, Jetty 12 and Spring 6.1 and GWT 2.12
* [x] Remove NIO, WebDAV, GAE, OSGi, RDF features deprecated in 2.5
* [ ] Move examples to dedicated repository easier to clone for users
* [ ] Refactoring unit tests to follow Maven organization (test in each module)

## RC1 (end of December)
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

## GA (mid-January)
* [ ] Upgrade documentation
* [ ] Deliver 2.6.0 to Maven Central

# Version 3.0

## Objectives
* Enable [MACH principles](https://machalliance.org/mach-principles)
* Embrace latest innovations
* Reboot user documentation

## Key results
* Enable [MACH architecture](https://macharchitecture.com/)
  * Embrace Microservices, API-first, Cloud-native, Headless
  * Support deployments to Kubernetes with Istio and Knative
* Embrace latest HTTP innovations
  * HTTP/2 and HTTP/3 support, server-side and client-side
  * REST & Protobuf converter as alternative to gRPC
* Embrace latest Java innovations
  * Upgrade from Java 17 to Java 21
  * GraalVM for reduced startup time
  * Virtual threads for improved scalability
  * HTTPS virtual hosting via SNI
* Embrace latest OAS innovations
  * OAS 3.1 support with dynamic code-first descriptions
  * Retrofit previous Swagger extension
* Reboot user documentation
  * Brand new website
  * Further embrace GitHub for project management
* Remove features deprecated in 2.6
  * GWT edition
  * Extensions Atom, GWT, JAXB, OData and Servlet