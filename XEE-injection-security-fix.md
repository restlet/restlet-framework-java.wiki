Identified hot spots
====================

* Representations that are used to parse XML stream: XMLRepresentation and its sub classes, plus others such as JacksonRepresentation, XStreamRepresentation, etc
Allow the user to parse safely or not the XML Stream at the representation level. Add attributes and their accessers, and probably constructors (in case the parsing happens directly when the Representation is instantiated)
* Automatic converters based on external libraries
Allow the user to set up safe or unsafe parsing for these converters. Safe parsing by default.
internal parsing code: make sure it it safe and can’t break down any application.

Introduction of a new server side (and perhaps client side) Filter
------------------------------------------------------------------

Add a new filter and its associated configuration service, at Application or Component level that allows to make some checks on the incoming entity.
could work on the entire entity which implies the filter consumes it, and is able to “restore” it for the next Restlet (a socket stream can only be read once)
could act as a proxy that transparently reads the incoming stream chunk by chunk and let other consumer read the representation’s stream.
Can make some checks and stop the stream
This may be a beginning for a kind of firewall service

One crucial key is the manipulation of the incoming representation and the ability to provide a stream for the end consumer.
Could be easily integrated to a current application, may also be applied to a client code.

Restlet user’s code integration
===============================

Is it possible to propose a solution that prevents the users of Restlet framework of updating their code?
Two versions of the Restlet framework are maintained at this time:
2.1 (stable)
future 2.2 (milestones, for the moment, API not fully stabilized, and can change)

The all other versions are not maintained
1.0.*
1.1.*
2.0.*

Technically speaking, we can update the representations and converters in order to cope by default with safe parsing (ie no DTD, no external entities, secure processing option activated). This could apply for both maintained versions, even if it changes the behavior of a stable release.
We can also provide by default the proposed filter. This could apply for both maintained versions, even if it changes the behavior of a stable release.

We can also recall the users of older versions to migrate to the stable one.

Actions to be taken
===================
Client and server sides : complete representations that parse XML streams with
three attributes (validatingDtd, expandingEntityRefs, secureProcessing) and their accessors
provide constructors in case the representation consumes directly the repsentation when it is instantiated
Client and server sides : provide system properties (such as org.restlet.representation.ObjectRepresentation.VARIANT_OBJECT_BINARY_SUPPORTED) in order to set up these values for all instances of such Representation classes
Server side : add a new filter and configuration service (activated by default).
review the parsing code, and add some test cases.
automatic converters: rely on settings via system variables (nb: users can still provide their own converters to the Engine). add some test cases.
