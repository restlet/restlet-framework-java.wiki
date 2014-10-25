# New features and enhancements

## Standards support

* **HTTP 2.0**
  * extend Restlet API accordingly
  * support via Netty and Jetty connectors
* **Server-Sent Events**
  * support long running representations
  * make it easy to fuel those representation via RxJava
* **WebSocket**
  * expose as an extra protocol, in a REST-compatible way
  * let developer reuse existing server resources
* **OAuth 2.0**: IN PROGRESS
  * complete implementation and tests
  * proper documentation

## Restlet API

* **Refactorings**
  * rename "org.restlet" package into just "restlet"
  * direct converters and connector configuration in Java
  * replace string constants by Java enums
  * support generics as representation root
  * transparent HTTP PATCH support (JSON and XML patch/diff)
  * new ValidationService for representation beans ([see spec](https://github.com/restlet/restlet-framework-java/wiki/Specifications-of-ValidatorService))
  * new CacheService for client calls optimization
  * add ServerProxy interface equivalent to ClientProxy
    * support annotated Java methods with get(), put(), etc. names
  * support variables in query parameters
  * use Objects#equals and #hashCode and #toString
* **Java 7 & 8**
  * don't make mandatory until is is more widespread, such as on AWS AMIs
  * enables HTTPS virtual hosting via Server Name Interface (SNI)
* **Multi-versionned extensions**
  * support multiple versions of main extensions (Jackson, etc.)
  * important when deploying to JavaEE servers which existing library dependencies

## Integrations

* **JAX-RS 2.0**
  * server-side and client-side
  * embedding JBoss RESTEasy core
  * integrate Restlet converters, connectors and routing/filtering
  * support Restlet Application as container
* **IDE tooling**
  * Eclipse plugin
  * Intelli/J plugin
  * consider web IDE plugins (CodeEnvy, etc.)
* **Mustache templates**
  * popular JS template language, with [port in Java](https://github.com/spullara/mustache.java)
  * interesting alternative to FreeMarker, Velocity and Thymeleaf
* **[Netty](http://netty.io/) 5.0**
  * target best performance in TechEmpower benchmark
  * revamp old 2.0 extension
* **[Vert.X](http://vertx.io/)**
  * extremely scalable, non-blocking, single threaded
  * consider specific edition
* **[RxJava](https://github.com/Netflix/RxJava/wiki)**
  * support [reactive programming](http://reactivex.io/intro.html)
  * server push use cases
* **[Quasar](http://www.paralleluniverse.co/quasar/)**
  * combine with Restlet API synchronicity with asynchronous IO (see [blog post](http://blog.paralleluniverse.co/2014/05/29/cascading-failures/))
  * provide lightweight threads for Java

# Project management

* **Mailing lists migration to Google Groups**
  * complete migration out of Tigris.org
  * [see example of TortoiseSVN](https://groups.google.com/forum/#!forum/tortoisesvn)
* **Use GitHub for release management**
  * see [user guide page](https://help.github.com/articles/editing-and-deleting-releases/) for this feature
  * make sure closed issues are properly referenced
  * see [Quasar releases](https://github.com/puniverse/quasar/releases) for an example
* **Improve packaging**
  * reduce size of the standalone Zip
  * consider moving Directory out of core
  * consider splitting it or downloading dependencies as a second step
  * distribute client-side profiles of JARs
    * reduce footprint, especially for Android edition
    * bundle [Jackson jr](https://github.com/FasterXML/jackson-jr) as a lighter JSON converter
    * consider support for [Android Sync Adapters](http://developer.android.com/training/sync-adapters/creating-sync-adapter.html)

# Send feed-back

Please contact us in the [mailing list](http://restlet.org/participate/) or [by email](mailto:contact@restlet.com?subject=Restlet Framework road map)