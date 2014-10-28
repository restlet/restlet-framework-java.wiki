### Features and enhancements

* **~~Java 7 requirement~~** : DONE
  * [better performance, security, network](http://www.oracle.com/technetwork/java/javase/jdk7-relnotes-418459.html)
  * modern Javadoc style
  * ensure core can still compile with Java 6 (Android and GWT compatibility)
* **Web API documentation and management** : IN PROGRESS
  * ~~integration with online APISpark platform~~
  * integration with embedded Swagger UI
  * ~~integration with API description languages (Swagger, RAML)~~
  * ~~introspection of various Java APIs for REST (Restlet API, JAX-RS API)~~
* **Jetty 9.2 upgrade** : IN PROGRESS
  * ~~client connector~~ : DONE
  * SPDY protocol : IN PROGRESS
* **Restlet API refactoring**
  * support exceptions conversion : IN PROGRESS
  * ~~direct access to raw HTTP headers~~: DONE
  * ~~remove 'public' qualifier from interface methods~~: DONE
  * ~~CORS (Cross-Origin Resource Sharing) headers support~~: IN PROGRESS

### Project management

* **Deprecations**
  * deprecate extensions planned for removal in V3.0
  * deprecate classes planned for moving in V3.0 (Directory, etc.)
* **Continuous integration enhancements**
  * daily Jenkins service execution
  * produce testing snapshots
  * produce web site updates
* **Revamp documentation** : IN PROGRESS
  * release notes with migration instructions from RF 2.2
  * better user guide

### Send feed-back

Please contact us in the [mailing list](http://restlet.org/participate/) or [by email](mailto:contact@restlet.com?subject=Restlet Framework road map)
