# Standards

* **HTML 5**
  * Server-Sent Events representations (long running, via RxJava)
  * WebSocket protocol, REST-compatible way by reusing ServerResource
  * compatible with [SockJS](https://github.com/sockjs/sockjs-client) and [Socket.io](http://socket.io/) clients
* **Android 4**
  * distribute lighter client-only JARs
  * bundle [Jackson jr](https://github.com/FasterXML/jackson-jr) as a lighter JSON converter
  * consider support for [Android Sync adapters](http://developer.android.com/training/sync-adapters/creating-sync-adapter.html)
* **OAuth 2**: IN PROGRESS
  * complete implementation and tests
  * proper documentation
* **OData 4**
  * integration contribution for V3 upgrade
  * upgrade to protocol V4
  * support batch requests, complex properties
* **HTTP 2**
  * extend Restlet API accordingly
  * support via Netty and Jetty connectors
  * automated PATCH support with JSON diff
* **Java 8**
  * not mandatory until more widespread, such as on AWS AMIs
  * enable HTTPS virtual hosting via Server Name Interface (SNI)
  * reuse Base 64 class

# Restlet API

* **New features**
  * transparent HTTP PATCH support (JSON and XML patch/diff)
  * ValidationService for representation beans ([see spec](https://github.com/restlet/restlet-framework-java/wiki/Specifications-of-ValidatorService))
  * client CacheService (HTTP 1.1 revalidation, in memory, local, ETag)
  * ServerProxy interface (support Java methods with get(), put() names)
  * Sections support
  * fluent builder pattern
* **Enhancements**
  * converters chaining
  * support generics as representation root
  * Directory listings with HTML tables
  * support variables in query parameters
  * ConverterService support generic collections at root of representations
* **Refactorings**
  * rename "org.restlet" package into just "restlet"
  * move Directory to HTML extension
  * direct converters and connector configuration in Java
  * replace string constants by Java enums
  * reduce call stack depth to simplify traces and reduce memory used
  * use Objects#equals and #hashCode and #toString

# Integrations

* **[APISpark](https://apispark.com)**
  * support API-first and Code-first approaches
  * enhance Introspector (JAXB and Bean Validation annotations, GAE Endpoints, Spring MVC, Grails, Play 2)
  * import & export API Blueprint, Google API Discovery and POSTMAN
  * offline API documentation, similar to Javadocs
  * embedded client SDK for APISpark's public API
  * generate client SDKs & server skeletons via APISpark API
  * sync descriptors, connectors & wrappers in APISpark
  * deployment and hosting of full stack APIs
  * enhance remote agent to support multiple APIs
* **[RESTEasy](http://resteasy.jboss.org/)**
  * server-side and client-side JAX-RS 2.0
  * embedding JBoss RESTEasy core
  * integrate Restlet converters, connectors and routing/filtering
  * support Restlet Application as container
* **[Netty](http://netty.io/)**
  * target top performance in [TechEmpower benchmark](http://www.techempower.com/benchmarks/)
  * revamp old 2.0 extension
* **[RxJava](https://github.com/Netflix/RxJava/wiki)**
  * support [reactive programming](http://reactivex.io/intro.html)
  * server push use cases with async/streaming representations
* **[JMustache](https://github.com/spullara/mustache.java)**
  * popular template language
  * interesting alternative to FreeMarker, Velocity and Thymeleaf
* **[Quasar](http://www.paralleluniverse.co/quasar/)**
  * combine Restlet API synchronicity with asynchronous IO (see [blog post](http://blog.paralleluniverse.co/2014/05/29/cascading-failures/))
  * provide lightweight threads for Java

# Tooling

* **Command line**
  * Restlet Shell
  * API generation services (client SDK, server skeletons, documentation)
  * scaffolding based on domain model (schema evolution, persistence code, API export)
* **IDE tooling**
  * Eclipse plugin
  * Intelli/J plugin
  * Maven plugin
  * Codenvy plugin

# Project management

* **Documentation**
  * user guide rework
  * new tutorial with complete example
* **Revise UX**
  * dev/test/prod modes, impacting error handling
  * more useful error messages with content negotiation
  * revisit tour, tutorial, user guide, javadocs
* **Mailing lists migration to Google Groups**
  * complete migration out of Tigris.org
  * [see example of TortoiseSVN](https://groups.google.com/forum/#!forum/tortoisesvn)
* **Use GitHub for release management**
  * see [user guide page](https://help.github.com/articles/editing-and-deleting-releases/) for this feature
  * make sure closed issues are properly referenced
  * see [Quasar releases](https://github.com/puniverse/quasar/releases) for an example
* **Distribution**
  * reduce size of the standalone Zip
  * consider splitting it or downloading dependencies as a second step
  * restrict p2 distribution to the OSGi edition only
  * merge EMF and e4 extensions into an Eclipse extension
  * publication of stable and testing artifacts to Maven central
* **Multi-versionned extensions**
  * support multiple versions of main extensions (Jackson, etc.)
  * important when deploying to JavaEE servers which existing library dependencies (consider specific editions)
* **Removals**
  * Windows installers
  * Tanuki Service Wrapper configuration and files
  * Restlet XML configuration
  * GWT edition and extension
  * CDDL and LGPL licensing options (only keep Apache and EPL)
  * lesser used/maintained extensions (e4, JDBC, JiBX, jSSLUtils, ROME, SIP, XDB, XStream, WADL)
  * Apache HTTP Client, Simple Server extensions to favor lower-level Jetty and Netty based IO connectors
  * older examples and related dependencies (db4o, etc.)
* **Easier contributions**
  * facilitate usage of other IDEs than Eclipse
  * new code formatter (larger lines, etc.)
  * consider migrating to [Gradle](http://www.gradle.org/)
  * consider splitting the repository into smaller ones
  * try removing the dependencies from the repository itself
  * reduce overall size of the Git repository (use GC, pruning, etc.)

# Send feed-back

Please contact us in the [mailing list](http://restlet.org/participate/) or [by email](mailto:contact@restlet.com?subject=Restlet Framework road map)