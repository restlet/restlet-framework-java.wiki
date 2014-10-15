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

## References

- TBD

# Design

# Implementation

# Testing

# FAQ
### Restlet Framework: 
#### How can I add information to the auto-generated Swagger definition ?

We will support Swagger annotations and implement tooling to add information on the introspected Swagger definition in the next version of Restlet Framework, in the meantime, you can use this workaround:

1. Extend the class SwaggerSpecificationRestlet and override either the method __getApiDeclaration__ or __getResourceListing__ (or both), depending on what information you want to customize. Example below on the ApiDeclaration's basePath:
```
public class CustomSwaggerSpecificationRestlet extends
        SwaggerSpecificationRestlet {

    public CustomSwaggerSpecificationRestlet(Context context) {
        super(context);
    }

    @Override
    public Representation getApiDeclaration(String category) {
        try {
            ApiDeclaration apiDeclaration = new JacksonRepresentation<ApiDeclaration>(
                    super.getApiDeclaration(category), ApiDeclaration.class)
                    .getObject();
            // manipulate the API declaration object as you wish
            apiDeclaration.setBasePath("MyBasePath");
            return new JacksonRepresentation<ApiDeclaration>(apiDeclaration);
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }
}
```

2. Then in your Restlet Application, attach your custom Restlet instead of the default one to your base router:

```
@Override
    public Restlet createInboundRoot() {

        Router baseRouter = new Router(getContext());
        CustomSwaggerSpecificationRestlet customRestlet = new CustomSwaggerSpecificationRestlet(
                getContext());
        customRestlet.setApiInboundRoot(this);
        attachSwaggerDocumentationRestlets(baseRouter, "/api-docs",
                customRestlet, "/api-docs/{resource}", customRestlet);
        return baseRouter;
}
```
