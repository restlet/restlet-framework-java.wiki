## Enhance the HTML extension

[#1005](https://github.com/restlet/restlet-framework-java/issues/1005)
 - add the HTML extension to the classpath of the application in order to take benefit of conversion of errors status to HTML. 

## Handling of converters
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

## Handling of authenticators
[#2450](https://github.com/restlet/apispark/issues/2450)
 - control has been transferred to the application
 - use Application#getRegisteredAuthenticators to add your own list of converter
 - automagical discover still available using the Application#discoverAuthenticators method
 - registering of default autenticators using Application#registerDefaultAuthenticators

## Configuration of helpers.
Parameters has been removed in favor of simple accessers

- org.restlet.ext.simple.SimpleServerHelper
  - defaultThreads
  - maxWaitTimeMs
- org.restlet.ext.simple.HttpsServerHelper
  - sslContextFactory
- org.restlet.engine.adapter.HttpServerHelper
  - useForwardedForHeader
  - adapter
- org.restlet.ext.sdc.SdcClientHelper
  - serverPort
  - enabledCipherSuites
  - sslContextFactory
- org.restlet.engine.adapter.HttpClientHelper
  - adapter
  - socketConnectTimeoutMs
- org.restlet.ext.oauth.HttpOAuthHelper
  - authPage
  - authPageTemplate
  - authPageTemplate
  - authSkipApproved
  - loginPage
- org.restlet.ext.nio.ServerConnectionHelper
  - useForwardedForHeader
  - reuseAddress
- org.restlet.ext.nio.ConnectionHelper
  - maxConnectionsPerHost
  - initialConnections
  - maxTotalConnections
  - persistingConnections
  - pipeliningConnections
  - pooledConnections
  - socketKeepAlive
  - socketOobInline
  - socketLingerTimeMs
  - socketNoDelay
  - socketReceiveBufferSize
  - socketReuseAddress
  - socketSendBufferSize
  - socketTrafficClass
- org.restlet.ext.nio.BaseHelper
  - controllerDaemon
  - controllerSleepTimeMs
  - minThreads
  - lowThreads
  - maxThreads
  - maxQueued
  - maxIoIdleTimeMs
  - maxThreadIdleTimeMs
  - tracing
  - workerThreads
  - inboundBufferSize
  - outboundBufferSize
  - directBuffers
  - throttleTimeMs
  - transport
- org.restlet.ext.nio.HttpsServerHelper
  - sslContextFactory
- org.restlet.ext.nio.HttpsClientHelper
  - sslContextFactory
- org.restlet.ext.nio.ClientConnectionHelper
  - proxyHost
  - proxyPort
  - socketConnectTimeoutMs
- org.restlet.ext.nio.ServerConnectionHelper
  - reuseAddress
- org.restlet.ext.jetty.HttpClientHelper
  - addressResolutionTimeout
  - bindAddress
  - bindPort
  - connectTimeout
  - dispatchIo
  - followRedirects
  - idleTimeout
  - maxConnectionsPerDestination
  - maxRedirects
  - maxRequestsQueuedPerDestination
  - requestBufferSize
  - responseBufferSize
  - stopTimeout
  - strictEventOrdering
  - tcpNoDelay
  - userAgentField
  - sslContextFactory</td>
- org.restlet.ext.jetty.HttpsServerHelper
  - sslContextFactory
- org.restlet.ext.jetty.JettyServerHelper
  - threadPool.minThreads
  - threadPool.maxThreads
  - threadPool.threadsPriority
  - threadPool.idleTimeout
  - threadPool.stopTimeout
  - connector.acceptors
  - connector.selectors
  - connector.acceptQueueSize
  - connector.idleTimeout
  - connector.soLingerTime
  - connector.stopTimeout
  - http.headerCacheSize
  - http.requestHeaderSize
  - http.responseHeaderSize
  - http.outputBufferSize
  - lowResource.period
  - lowResource.threads
  - lowResource.maxMemory
  - lowResource.maxConnections
  - lowResource.idleTimeout
  - lowResource.stopTimeout
  - spdy.version
  - spdy.pushStrategy

- org.restlet.engine.adapter.HttpClientHelper
  - adapter
  - socketConnectTimeoutMs
- org.restlet.ext.javamail.JavaMailClientHelper
  - startTls
  - debug
  - representationMessageClass
- org.restlet.ext.httpclient.HttpClientHelper
  - followRedirects
  - hostnameVerifier
  - idleCheckInterval
  - idleTimeout
  - maxConnectionsPerHost
  - maxTotalConnections
  - proxyHost
  - proxyPort
  - retryHandler
  - socketTimeout
  - stopIdleTimeout
  - tcpNoDelay
  - sslContextFactory

- org.restlet.engine.connector.NetServerHelper
  - minThreads
  - maxThreads
  - maxQueued
  - maxThreadIdleTimeMs
- org.restlet.engine.connector.HttpClientHelper
  - allowUserInteraction
  - chunkLength
  - followRedirects
  - readTimeout
  - socketConnectTimeoutMs
  - sslContextFactory
  - useCaches
- org.restlet.engine.connector.FtpClientHelper
  - allowUserInteraction
  - readTimeout
  - socketConnectTimeoutMs
  - useCaches
- org.restlet.engine.local.LocalClientHelper
  - timeToLive
  - defaultLanguage
- org.restlet.engine.local.FileClientHelper
  - temporaryExtension
  - resumeUpload
- org.restlet.engine.connector.HttpsServerHelper
  - sslContextFactory
- org.restlet.engine.ssl.DefaultSslContextFactory
  - disabledCipherSuites
  - disabledProtocols
  - enabledCipherSuites
  - enabledProtocols
  - keyManagerAlgorithm
  - keyStorePath
  - keyStorePassword
  - keyStoreType
  - keyPassword
  - needClientAuthentication
  - protocol
  - secureRandomAlgorithm
  - trustManagerAlgorithm
  - trustStorePassword
  - trustStorePath
  - trustStoreType
  - wantClientAuthentication

