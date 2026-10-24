# thboileau: analysis of the open issue backlog

> Working notes prepared by @thboileau with AI assistance (Claude), snapshot of the open issues on 2026-10-23 (278 open issues, 178 analysed against the `2.7` and `3.0` code). Not an official Restlet position; verdicts were not run.

* [Breaking-change candidates for 3.0](wiki/thboileau-Breaking-changes-3.0): 11 themes plus an ordered plan for the converter / engine SPI (RFC 3986, 9110, 9111, 6265, converters, GraalVM...)
* [Bugs worth fixing in 2.7 and 3.0](wiki/thboileau-Bugs-2.7-3.0)
* [Open issues that can probably be closed](wiki/thboileau-Obsolete-issues): dropped extensions, already fixed, stale

Method: issues fetched with `gh`, triaged in batches by a small model, shortlisted (core / engine), then each checked against the 2.7 and 3.0 trees and mapped to the RFC it touches, even when the issue does not mention one.
