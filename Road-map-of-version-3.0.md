### New features and enhancements

* **HTTP 2.0 semantics**
  * extend Restlet API accordingly
* **Hybrid asynchronicity**
  * in addition synchronicity mode
  * all levels: IO controller, call processing, parsing and formatting
* **Restlet API refactoring**
  * rename "org.restlet.*" package into just "restlet.*"
  * direct converters and connector configuration in Java
  * replace string constants by Java enums
  * support generics as representation root
  * transparent HTTP PATCH support (JSON and XML patch/diff)
  * new ValidationService for representation beans ([see spec](https://github.com/restlet/restlet-framework-java/wiki/Specifications-of-ValidatorService))
  * new CacheService for client calls optimization
  * add ServerProxy interface equivalent to ClientProxy
    * support annotated Java methods with get(), put(), etc. names
  * support variables in query parameters
* **Support for Java 8**
  * don't make mandatory until is is more widespread, such as on AWS AMIs
  * enables HTTPS virtual hosting via Server Name Interface (SNI)

### Project management

* **Mailing lists migration to Google Groups**
  * complete migration out of Tigris.org
  * [see example of TortoiseSVN](https://groups.google.com/forum/#!forum/tortoisesvn)
* **Improve packaging**
  * reduce size of the standalone Zip
  * consider moving Directory out of core
  * consider splitting it or downloading dependencies as a second step
  * distribute client-side profiles of JARs
    * reduce footprint, especially for Android edition
    * bundle [Jackson jr](https://github.com/FasterXML/jackson-jr) as a lighter JSON converter
    * consider support for [Android Sync Adapters](http://developer.android.com/training/sync-adapters/creating-sync-adapter.html)

### Integrations

* **JAX-RS 2.0 support**
  * server-side and client-side
  * embedding JBoss RESTEasy core
* **IDE tooling**
  * Eclipse plugin
  * Intelli/J plugin
  * consider web IDE plugins (CodeEnvy, etc.)
* **Mustache template extension**
  * popular JS template language, with [port in Java](https://github.com/spullara/mustache.java)
  * interesting alternative to FreeMarker, Velocity and Thymeleaf
* **Netty 5.0 integration**
  * target best performance in TechEmpower benchmark
  * revamp old 2.0 extension
* **[Vert.X](http://vertx.io/) integration**
  * consider specific edition
  * consider [RxJava](https://github.com/Netflix/RxJava/wiki) support
  * support W3C Server-Sent Events use case  
* **[Quaser](http://www.paralleluniverse.co/quasar/) integration**
  * promising lightweight threads for Java

### Standards

* **OAuth 2.0 support**: IN PROGRESS
  * complete implementation and tests
  * proper documentation
* **WebSocket support**
  * expose as an extra protocol, in a REST-compatible way
  * let developer reuse existing server resources

### Send feed-back

Please contact us in the [mailing list](http://restlet.org/participate/) or [by email](mailto:contact@restlet.com?subject=Restlet Framework road map)
