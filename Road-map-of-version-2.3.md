### Features and enhancements

* **~~Java 7 requirement~~** : DONE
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
* **OData 3.0 upgrade** : IN PROGRESS
  * Protocol V3 : DONE
  * Batch requests : DONE
  * Complex properties: DONE
  * User guide : TO DO
* **Jetty 9.2 upgrade** : IN PROGRESS
  * ~~client connector~~ : DONE
  * SPDY protocol : IN PROGRESS
* **Restlet API refactoring**
  * ~~direct access to raw HTTP headers~~: DONE
  * ~~remove 'public' qualifier from interface methods~~: DONE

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
