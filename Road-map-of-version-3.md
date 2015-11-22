# Standards

* **HTTP 2**
  * extend Restlet API accordingly
  * support via Netty and Jetty connectors
  * automated PATCH support with JSON diff
* **Java SE 8**
  * mandatory as it is now more widespread (AWS AMI since Sept 2014)
  * enable HTTPS virtual hosting via Server Name Interface (SNI)
  * reuse Base 64 class
  * support JMX for easier monitoring and debugging in production
* **Android 4**
  * distribute lighter client-only JARs
  * bundle [Jackson jr](https://github.com/FasterXML/jackson-jr) as a lighter JSON converter
  * [i-Jetty](https://github.com/jetty-project/i-jetty) connector for embedded HTTP servers
  * consider support for [Android Sync adapters](http://developer.android.com/training/sync-adapters/creating-sync-adapter.html)
* **OAuth 2**: IN PROGRESS
  * complete implementation and tests
  * proper documentation
* **HTML 5**
  * Server-Sent Events representations (long running, SSE media type)
  * WebSocket protocol, REST-compatible way by reusing ServerResource
  * compatible with [SockJS](https://github.com/sockjs/sockjs-client) and [Socket.io](http://socket.io/) clients
* **OData 4**
  * integration contribution for V3 upgrade
  * upgrade to protocol V4
  * support batch requests, complex properties
  * consider Apache Olingo integration
* **MQTT 3**
  * protocol gaining importance in the IoT/M2M space
  * consider a mapping to Restlet API and a Netty based connector

# Restlet API

* **New features**
  * transparent HTTP PATCH support (JSON and XML patch/diff)
  * ValidationService for representation beans ([see spec](https://github.com/restlet/restlet-framework-java/wiki/Specifications-of-ValidatorService))
  * client CacheService (HTTP 1.1 revalidation, in memory, local, ETag)
  * ServerProxy interface (support Java methods with get(), put() names)
  * Sections support
  * server-side annotations for API implementation configuration (@Endpoint, @Resource)
  * fluent builder pattern
* **Enhancements**
  * converters chaining
  * support generics as representation root
  * Directory listings with HTML tables
  * support variables in query parameters
* **Refactorings**
  * rename "org.restlet.*" package into just "restlet.*"
  * rename "org.restlet.ext.*" package into just "restletx.*"
  * move Directory to HTML extension
  * direct converters and connector configuration in Java
  * replace string constants by Java enums
  * reduce call stack depth to simplify traces and reduce memory used
  * use Objects#equals and #hashCode and #toString
  * expose FileResource in the public API based on DirectoryServerResource

# Integrations

* **[Netty](http://netty.io/)**
  * target top performance in [TechEmpower benchmark](http://www.techempower.com/benchmarks/)
  * revamp old 2.0 extension
* **[RESTEasy](http://resteasy.jboss.org/)**
  * server-side and client-side JAX-RS 2.0
  * embedding JBoss RESTEasy core
  * integrate Restlet converters, connectors and routing/filtering
  * support Restlet Application as container
* **[APISpark](https://apispark.com)**
  * support API-first and Code-first approaches
  * enhance Introspector (Jackson, JAXB and Bean Validation annotations, GAE Endpoints, Spring MVC, Grails, Play 2 APIs)
  * import & export API Blueprint, Google API Discovery and POSTMAN
  * offline API documentation, similar to Javadocs
  * embedded client SDK for APISpark's public API
  * generate client SDKs & server skeletons via APISpark API
  * sync descriptors, connectors & wrappers in APISpark
  * deployment and hosting of full stack APIs
  * enhance remote agent to support multiple APIs
  * provide local server-side caching
* **[RxJava](https://github.com/Netflix/RxJava/wiki)**
  * support [reactive programming](http://reactivex.io/intro.html)
  * server push use cases with async/streaming representations
* **[JMustache](https://github.com/spullara/mustache.java)**
  * popular template language
  * interesting alternative to FreeMarker, Velocity and Thymeleaf
* Spring MVC and Swagger Annotations
  * add support in Introspector and at runtime on top of Restlet API/Engine

# Tooling

* **IDE plug-ins**
  * Eclipse plugin
  * Intelli/J plugin
  * Codenvy plugin
* **CI plug-ins**
  * Ant tasks
  * Maven plug-in
  * Gradle plug-in
  * Jenkins plug-in

# Project management

* **Continuous integration enhancements**
  * daily Jenkins service execution
  * produce testing snapshots
  * produce web site updates
* **Revise documentation**
  * revisit introduction (hello world, guided features tour)
  * rework user guide (move reference content to Javadocs, replace with tutorial/best practice/cookbook content)
  * improve javadocs (deeper content, consistent navigation bar with product logo, fix links)
  * more useful error messages with content negotiation
  * GitHub for release management
    * see [user guide page](https://help.github.com/articles/editing-and-deleting-releases/) for this feature
    * make sure closed issues are properly referenced
    * see [Quasar releases](https://github.com/puniverse/quasar/releases) for an example
  * document use cases and life cycle phases
    * craft, implement, deploy, etc.
    * explain how to put into production, document, debug, etc.
* **Distribution**
  * reduce size of the standalone Zip (remove Javadocs, etc.)
  * consider splitting it or downloading dependencies as a second step
  * restrict p2 distribution to the OSGi edition only
  * consider publication of stable and testing artifacts to Maven central
  * support multiple versions of main extensions (Jackson, etc.)
  * important when deploying to Java EE servers which existing library dependencies (consider specific editions)
* **Removals**
  * Restlet XML configuration (replace by a better Spring XML configuration support)
  * lesser used/maintained extensions (e4, JDBC, JiBX, jSSLUtils, ROME, SIP, WebDAV, XDB, XStream)
  * Apache HTTP Client, Simple Server extensions to favor lower-level Jetty and Netty based IO connectors
  * older examples and related dependencies (db4o, etc.)
* **Easier contributions**
  * migration to Google Groups
    * stop usage of Tigris.org
    * [see example of TortoiseSVN](https://groups.google.com/forum/#!forum/tortoisesvn)
  * facilitate usage of other IDEs than Eclipse
  * new code formatter (larger lines, etc.)
  * consider migrating to [Gradle](http://www.gradle.org/)
  * consider splitting the repository into smaller ones
  * try removing the dependencies from the repository itself
  * reduce overall size of the Git repository (use GC, pruning, etc.)

# Send feed-back

Please contact us in the [mailing list](http://restlet.org/participate/) or [by email](mailto:contact@restlet.com?subject=Restlet Framework road map)