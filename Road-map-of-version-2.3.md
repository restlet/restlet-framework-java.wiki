### Features and enhancements

* **Java 7 requirement** : DONE
  * [better performance, security, network](http://www.oracle.com/technetwork/java/javase/jdk7-relnotes-418459.html)
  * modern Javadoc style
  * ensure core can still compile with Java 6 (Android and GWT compatibility)
* **Web API documentation and management** : IN PROGRESS
  * integration with online APISpark platform : IN PROGRESS
  * integration with embedded Swagger : IN PROGRESS
  * integration with various API description languages
    * WADL, Google Discovery, Swagger, RAML, API Blueprint, etc.
  * introspection of various Java APIs for REST : IN PROGRESS
    * Restlet API, JAX-RS API, Spring REST API, Google Endpoints API, etc.
  * tooling to generate client SDKs & server skeletons
    * integrated with APISpark online service
    * available as Ant tasks and Maven plugins
* **Jetty 9.2 upgrade** : IN PROGRESS
  * client connector : DONE
  * SPDY protocol : IN PROGRESS
* **Netty 5.0 integration**
  * target best performance in TechEmpower benchmark
  * revamp old 2.0 extension
* **[Vert.X](http://vertx.io/) integration**
  * consider specific edition
  * consider [RxJava](https://github.com/Netflix/RxJava/wiki) support
  * support W3C Server-Sent Events use case  
* **[Quaser](http://www.paralleluniverse.co/quasar/) integration**
  * promising lightweight threads for Java
* **WebSocket support**
  * expose as an extra protocol, in a REST-compatible way
  * let developer reuse existing server resources
* **Restlet API refactoring**
  * direct converters and connector configuration
  * direct access to raw HTTP headers
  * replace string constants by enums
  * remove 'public' qualifier from interface methods
* **JAX-RS 2.0 support**
  * server-side and client-side
  * embedding JBoss RESTEasy core
* **OAuth 2.0 support** : IN PROGRESS
  * complete implementation and tests
  * proper documentation
* **Restlet API enhancements**
  * support generics as representation root
  * CORS (Cross-Origin Resource Sharing) headers support
  * transparent HTTP PATCH support (JSON and XML patch/diff)
  * new ValidationService for representation beans ([see spec](https://github.com/restlet/restlet-framework-java/wiki/ValidatorService-specifications))
  * new CacheService for client calls optimization
  * support exceptions conversion : IN PROGRESS
  * add ServerProxy interface equivalent to ClientProxy
    * support annotated Java methods with get(), put(), etc. names
  * support variables in query parameters
* **Mustache template extension**
  * popular JS template language, with [port in Java](https://github.com/spullara/mustache.java)
  * interesting alternative to FreeMarker, Velocity and Thymeleaf
* **Distribute client-side profiles of JARs**
  * reduce footprint, especially for Android edition
  * bundle [Jackson jr](https://github.com/FasterXML/jackson-jr) as a lighter JSON converter
  * consider support for [Android Sync Adapters](http://developer.android.com/training/sync-adapters/creating-sync-adapter.html)

### Project management

* **Continuous integration enhancements**
  * daily Jenkins service execution
  * produce testing snapshots
  * produce web site updates
* **Revamp documentation** : IN PROGRESS
  * new PetStore like tutorial
  * better user guide
* **Mailing lists migration to Google Groups**
  * complete migration out of Tigris.org
  * [see example of TortoiseSVN](https://groups.google.com/forum/#!forum/tortoisesvn)

### Send feed-back

Please contact us in the [mailing list](http://restlet.org/participate/) or [by email](mailto:contact@restlet.com?subject=Restlet Framework road map)
