# Version 2.5

## Goals
* Facilitate community contributions
* Reduce maintenance burden
* Move to Maven build, GitHub Packages and Maven Central
* Facilitate migration away from 2.4 and Ant build
* ETA is November ‘24

## RC1 (mid-November)
* Test dynamic adaptation of handling of logs in Java SE vs EE
* Test Maven dependencies in regular user application
* Deliver RC1 to Maven Central repository

## GA (end of November)
* Remove deprecated code in GWT edition
* Remove deprecated Component.statusService 
* Upgrade documentation
  * Fix links in user guide and tutorial
  * In particular, prevent redirections to restlet.github,io
  * Mention this [CVE](https://github.com/restlet/restlet-framework-java/security/dependabot/5) requiring to upgrade Spring and the JDK (users need to override the version of Spring in their projects)

# Version 2.6

## Goals
* Upgrade from Java 8 to Java 17
* Upgrade from Java EE to Jakarta EE 9
* Upgrade key dependencies for Long Term Support
* Further reduce maintenance of heritage scope
* Remove need for Qlik’s internal branch

## RC1 (early December)
* Move from javax.* to jakarta.* packages
* Upgrade to Jetty 12 (standalone core API, Jakarta Servlet, see [this issue](https://github.com/restlet/restlet-framework-java/issues/1396))
* Upgrade to Spring 6.1 (Jakarta Servlet)
* Upgrade to [FileUpload](https://commons.apache.org/proper/commons-fileupload/commons-fileupload2-jakarta-servlet6/) 2.0.0 M2 (Jakarta Servlet)
* Upgrade to GWT 2.11 (Jakarta Servlet)
* Port changes on Qlik’s internal branch back to the OSS code base
* Remove code deprecated in V2,4
  * NIO, WebDAV support
  * GAE, OSGi, RDF extensions
* Deprecate code for removal in V3.0
  * Atom, GWT, JAXB, OData, Servlet extensions
  * GWT edition

## GA (end of December)
* Upgrade documentation

# Version 3.0

## Goals
* Upgrade from Java 17 to Java 21
* Focus on cloud native environments
  * Enable microservices, micro-frontends, service meshes or serverless
  * Kubernetes, Istio, Knative, etc.
* Resume innovation
  * Virtual threads for improved scalability
  * GraalVM for reduced startup time
  * HTTP/2 and HTTP/3, server-side and client-side
  * HTTPS virtual hosting via SNI
  * OAS 3.1
* Brand new web site
  * Reboot of user documentation
