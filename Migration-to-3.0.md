
* enhance the HTML extension

[#1005](https://github.com/restlet/restlet-framework-java/issues/1005)
 - add the HTML extension to the classpath of the application in order to take benefit of conversion of errors status to HTML. 

* Handling of converters
[#2450](https://github.com/restlet/apispark/issues/2450)
 - control has been transferred to the application
 - it helps to give a right precedence fotr converters
 - use Application#getRegisteredConverters to add your own list of converter
 - automagical discover still available using the Application#discoverConverters method
 - registering of default convertor using Application#registerDefaultConverters

Sample code 
```java
    public MyApplication() {
        super();
        getRegisteredConverters().add(new JacksonConverter());
    }
```

In case of using ConverterService all alone, ConverterService defines also its own list of converters.

* Handling of authenticators
[#2450](https://github.com/restlet/apispark/issues/2450)
 - control has been transferred to the application
 - use Application#getRegisteredAuthenticators to add your own list of converter
 - automagical discover still available using the Application#discoverAuthenticators method
 - registering of default autenticators using Application#registerDefaultAuthenticators
