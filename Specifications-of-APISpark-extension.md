# Requirements

The aim of the extension is to integrate Restlet Framework with APISpark and help RF developers taking advantage of both the framework and the online platform of Restlet. Integration will take various forms such as API sketching/modeling, documentation, promotion, tooling access, management or hosting.

## High priority

* Document an existing RF-based web API within APISpark
* don’t overwhelm the code with documentation info
* Introspect Restlet API based web API definitions and push them to APISpark
* Programmatically invoke the APISpark meta API from RF

## Medium priority

* Synchronize web API changes initiated from both RF and AS sides
* do not overwrite manual descriptions on update
* Introspect JAX-RS API based web API definitions and push them to APISpark
* Introspect Swagger API based web API definitions and push them to APISpark
* Client SDK and server skeleton generation (Ant + API)
* Manage RF based web APIs from APISpark in proxy mode and indirect mode
* support pushing API access log data back to AS
* support users provisioning from AS

## Low priority

* Push server skeleton generation from AS into GitHub repository
* Pull API definition changes from GitHub repository into AS
* Embeddable API documentation served by APISpark
* Introspect Spring REST API based web API definitions and push them to APISpark
* Introspect Google Cloud Endpoints API based web API definitions and push them to APISpark
* Host RF based web API in APISpark with proper containerization

# Analysis

For a user to be able to consume the web API (and generate client kits), we need to display a certain level of information. 

Current models in APISpark
APISpark currently has three different levels in its model:
* Web API contract: its most reusable part
* Web API implementation: either local or remote (RF based in our case)
* Web API runtime: includes endpoints aspects. 



The web API contract still lacks four pieces of information to reach the level required for a complete documentation.

* Endpoint
* Authentication
* Authorization
* License

## References

- TBD

# Design

# Implementation

# Testing
