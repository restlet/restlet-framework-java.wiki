### Higher priority
* **Web API documentation**
  * integration with online APISpark platform
  * integration with embedded Swagger
* **OAuth 2.0 support**
  * complete implementation and tests
  * proper documentation
* **JAX-RS 2.0 support**
  * server-side and client-side
  * embedding JBoss RESTEasy core
* **Restlet API refactoring**
  * direct converters configuration
  * direct connectors configuration
  * direct access to raw HTTP headers
  * replace string constants by enums
  * remove 'public' qualifier from interface methods
* **Revamp documentation**
  * new tutorial
  * better user guide

### Medium priority
* **Java 7 requirement**
  * modern Javadoc style
* **Jetty 9.1 upgrade**
  * client connector
  * SPDY and HTTP 2.0 protocols
* **Netty 5.0 integration**
  * target best performance in TechEmpower benchmark
  * revamp old 2.0 extension
* **Restlet API enhancements**
  * CORS (Cross-Origin Resource Sharing) headers support
  * transparent HTTP PATCH support (JSON and XML patch/diff)
  * new ValidationService for representation beans
  * new CacheService for client calls optimization
  * support exceptions conversion
  * add ServerProxy interface equivalent to ClientProxy
    * support annotated Java methods with get(), put(), etc. names
  * support variables in query parameters

### Lower priority
* **Continuous integration**
  * Travis integration with GitHub to test commits
  * Jenkins service to produce daily snapshots
* **Distribute client-side profiles of JARs**
  * reduce footprint, especially for Android edition
* **Mailing lists migration to Google Groups**
  * complete migration out of Tigris.org

### Send feed-back

Please contact us in the [mailing list](http://restlet.org/participate/) or [by email](mailto:contact@restlet.com?subject=Restlet Framework road map)
