# Bugs worth fixing in 2.7 and/or 3.0

> **Working notes, not an official Restlet position.** Prepared by @thboileau with AI assistance (Claude) from the open issues (snapshot 2026-10-23) and a read of the `2.7` and `3.0` sources. Verdicts come from reading the code and were **not run**: write a failing test before acting on any item.

Index: [thboileau section](wiki/thboileau-Index)

Source: the per-issue verification tables (open issues only). "Both" = same defect in 2.7 and 3.0 (the verifier found identical code in most cases).
Effort S/M/L. The evidence comes from quick greps by a model. Reproduce with a test before fixing.

## A. Confirmed in both branches, small fixes (S)

| Issue | Defect | Where | Fix |
|---|---|---|---|
| [#554](https://github.com/restlet/restlet-framework-java/issues/554) | `CookieAuthenticator` continues the chain after a login redirect | `CookieAuthenticator.java:166-185` | Return STOP when the status is a redirection |
| [#1185](https://github.com/restlet/restlet-framework-java/issues/1185) | `JacksonConverter` (also Gson/Json) tests `APPLICATION_JSON.isCompatible(...)` only, so `application/vnd.x+json` is not matched and a higher-scoring converter wins (confirmed in 3.0 by `MediaType.includes` direction) | Jackson/Gson/Json `isCompatible` | Also test `APPLICATION_ALL_JSON`; add a test with a competing converter; note in `changes.md` |
| *(new, no ticket)* | `Vary: Origin` missing when CORS echoes the origin: shared caches can mix origins | `CorsResponseHelper` | Add `Vary: Origin`; failing test first (not run) |
| [#567](https://github.com/restlet/restlet-framework-java/issues/567) | NPE with a null `Variant` in `DefaultConverter` and `JacksonConverter.toRepresentation` | `DefaultConverter.java:130-142,257-279`; Jackson `:136,198` | Null-guard `target` |
| [#580](https://github.com/restlet/restlet-framework-java/issues/580) | Relative `Content-Location` fails (error 1001): `getTargetRef` needs a base ref | `HeaderUtils.java:467-470` | Write the reference as is |
| [#742](https://github.com/restlet/restlet-framework-java/issues/742) | NPE decoding `http:///` | `Reference.java:122-128` | Null check |
| [#745](https://github.com/restlet/restlet-framework-java/issues/745) | `no-cache="field"` is quoted twice | `CacheDirective.java:162`, `HeaderWriter.java:161-164` | Remove one quoting layer |
| [#760](https://github.com/restlet/restlet-framework-java/issues/760) | `FileRepresentation` leaves files locked | `IoUtils.java:67-69` | `finally` close |
| [#801](https://github.com/restlet/restlet-framework-java/issues/801) | `DirectoryServerResource` mishandles names with several dots (`jquery-1.8.0.min.js`) | `DirectoryServerResource.java:748` | Match `baseName + "."` |
| [#1269](https://github.com/restlet/restlet-framework-java/issues/1269) | `Restlet.finalize()` stops applications when a `HostRoute` is GC'd | `Restlet.java:142` | Remove `finalize()` |
| [#1385](https://github.com/restlet/restlet-framework-java/issues/1385) | Non-numeric `X-Forwarded-Port` breaks request handling | `ReferenceUtils.java:87` | First token, catch `NumberFormatException` |
| [#1175](https://github.com/restlet/restlet-framework-java/issues/1175) | Unsynchronized `Router.detach` (index loop + remove) | `Router.java:294-302` | Synchronize / `removeIf` |
| [#1184](https://github.com/restlet/restlet-framework-java/issues/1184) | `Warning` header parser throws on `400 "text"` | `WarningReader.java:50-52` | Lenient parsing |
| [#1137](https://github.com/restlet/restlet-framework-java/issues/1137) | `ClientResource.get(MediaType)` discards client preferences | `ClientResource.java:957` | Clone the current `ClientInfo` |
| [#410](https://github.com/restlet/restlet-framework-java/issues/410) | `ClientResource.wrap()` ignores `getRequestVariants()` | `ClientInvocationHandler:204-215` | Set the request media type |
| [#375](https://github.com/restlet/restlet-framework-java/issues/375) | RIAP `host` redirection routing | `Redirector.serverRedirect ~430-450` | `setHostRef(null)` |
| [#238](https://github.com/restlet/restlet-framework-java/issues/238) | `Redirector` does not normalize the target | `Redirector.java:208-219` | `normalize()` |
| [#76](https://github.com/restlet/restlet-framework-java/issues/76) | Relative `file:` URI in `Directory` | `Directory.java:93` | Resolve against the working directory |
| [#915](https://github.com/restlet/restlet-framework-java/issues/915) | `agent.properties` stale / null agent name | `ClientInfo.getAgentName` | Update/fallback |
| [#1505](https://github.com/restlet/restlet-framework-java/issues/1505) | `PosixFilePermissions` used unconditionally (Windows) | `LocalClientHelper.java:17,64` | Check supported views |

## B. Confirmed, medium

| Issue | Defect | Where | Fix |
|---|---|---|---|
| [#1370](https://github.com/restlet/restlet-framework-java/issues/1370) | Deadlock on class init: `Engine.getInstance` ↔ `Method.<clinit>` | `Engine.java:213/320/330` | Holder idiom / break the static cycle |
| [#792](https://github.com/restlet/restlet-framework-java/issues/792) | `Application.getCurrent()` not restored after a RIAP request | `ApplicationHelper.java:53-62` | Save/restore in `finally` |
| [#795](https://github.com/restlet/restlet-framework-java/issues/795) | Representation not always released (HEAD/204/205/304/1xx) | `RangeFilter.java:79,112` | `release()` before nulling the entity |
| [#1014](https://github.com/restlet/restlet-framework-java/issues/1014) | StackOverflowError on very long URLs → 404 | `Template.java:636` | Atomic quantifiers, or 400/414 |
| [#433](https://github.com/restlet/restlet-framework-java/issues/433) | Unsupported `Content-Encoding` on a request is passed through silently | `Decoder.java:121-142` | Answer 415 |
| [#582](https://github.com/restlet/restlet-framework-java/issues/582) | `TunnelFilter` restricted to GET/HEAD | `TunnelFilter.java:224-227` | Make configurable |
| [#1062](https://github.com/restlet/restlet-framework-java/issues/1062) | No `filename*` (RFC 8187) in `Content-Disposition` | `DispositionWriter/Reader` | UTF-8 percent-encoding |
| [#1455](https://github.com/restlet/restlet-framework-java/issues/1455) | Basic auth charset: challenge says UTF-8, server decodes ISO-8859-1 | `HttpBasicHelper.java:53-66,154` | Remember the charset |
| [#1198](https://github.com/restlet/restlet-framework-java/issues/1198) | Standard headers set by the user are ignored | `HeaderUtils.java:541-546` | See breaking-changes §4 |
| [#1334](https://github.com/restlet/restlet-framework-java/issues/1334) | `Max-Age` quoted in `Set-Cookie` | `CookieSettingWriter.java:94` | Always unquoted |
| [#429](https://github.com/restlet/restlet-framework-java/issues/429) | `OPTIONS *` not supported | Netty adapter | Asterisk-form handling |
| [#719](https://github.com/restlet/restlet-framework-java/issues/719) | `handleInbound` returns null after `doError` | `ClientResource.java:1046-1060` | Return the entity |
| [#1022](https://github.com/restlet/restlet-framework-java/issues/1022)/#1397 | Weak defaults: `SunX509`, protocols | `DefaultSslContextFactory.java:243,687` | Platform defaults (3.0) |
| [#401](https://github.com/restlet/restlet-framework-java/issues/401), [#380](https://github.com/restlet/restlet-framework-java/issues/380) | No `nonProxyHosts`, no `SSLParameters` | Client helpers | Additive |
| [#511](https://github.com/restlet/restlet-framework-java/issues/511) | Multiple ranges unsupported | `RangeFilter.java:60-61` | Feature |

## C. 2.7-only (already gone or different in 3.0)

| Issue | 2.7 defect | 3.0 |
|---|---|---|
| [#363](https://github.com/restlet/restlet-framework-java/issues/363) | No automatic `100-Continue` | Fixed (`NettyServerHandler.java:109-113`). Backport candidate |
| [#916](https://github.com/restlet/restlet-framework-java/issues/916) | Async callback not triggered on an unreachable host (`ClientAdapter.java:60-76`) | `ClientAdapter` removed. Verify on Netty |
| [#959](https://github.com/restlet/restlet-framework-java/issues/959) | IPv6 host without brackets in `HttpRequest` | Adapter removed. Check the Netty path |
| [#744](https://github.com/restlet/restlet-framework-java/issues/744) | Internal connector ignores `socketConnectTimeoutMs` | No internal connector. Netty uses `connectTimeout` |
| [#337](https://github.com/restlet/restlet-framework-java/issues/337) | Client ignores SSL parameters | Fixed in 3.0 (`NettyClientHelper`) |

## D. Fixed in code but still open (close with a regression test)

[#23](https://github.com/restlet/restlet-framework-java/issues/23) (multipart exists), [#216](https://github.com/restlet/restlet-framework-java/issues/216) (CORS), [#305](https://github.com/restlet/restlet-framework-java/issues/305), [#307](https://github.com/restlet/restlet-framework-java/issues/307), [#318](https://github.com/restlet/restlet-framework-java/issues/318), [#368](https://github.com/restlet/restlet-framework-java/issues/368), [#390](https://github.com/restlet/restlet-framework-java/issues/390), [#434](https://github.com/restlet/restlet-framework-java/issues/434), [#452](https://github.com/restlet/restlet-framework-java/issues/452), [#453](https://github.com/restlet/restlet-framework-java/issues/453), [#604](https://github.com/restlet/restlet-framework-java/issues/604), [#708](https://github.com/restlet/restlet-framework-java/issues/708), [#733](https://github.com/restlet/restlet-framework-java/issues/733), [#997](https://github.com/restlet/restlet-framework-java/issues/997), [#1317](https://github.com/restlet/restlet-framework-java/issues/1317), [#1402](https://github.com/restlet/restlet-framework-java/issues/1402), and [#1182](https://github.com/restlet/restlet-framework-java/issues/1182) (NPE fixed in 2.3.6).

## D2. Corrections from the topics notes
- [#699](https://github.com/restlet/restlet-framework-java/issues/699): in 3.0 `isCompatible` rejects `text/plain`, so Jackson is not selected at all (not the Smile-first symptom). Needs a configurable media-type mapping (feature, additive), see `breaking-changes-3.0.md` §6b.
- [#1261](https://github.com/restlet/restlet-framework-java/issues/1261): notes say Done (grep only); my audit suggests rechecking `ReferenceUtils` (X-Forwarded-*).
- [#554](https://github.com/restlet/restlet-framework-java/issues/554): valid by code reading in both analyses, not reproduced at runtime. Suggested test: POST valid credentials to a login path with no resource, `?targetUri=/home`, expect 303 + `Location` + `Credentials` cookie and the next restlet not invoked.
- [#331](https://github.com/restlet/restlet-framework-java/issues/331): the notes mark it DONE (only `IOException` declared); `Resource.java:815` still maps any `Exception` to 415, so I keep it as open.
- [#1334](https://github.com/restlet/restlet-framework-java/issues/1334): confirmed in both analyses (`CookieSettingWriter` quotes attribute values when `version > 0`).

## E. Unclear: need a reproduction before any work

[#145](https://github.com/restlet/restlet-framework-java/issues/145), [#146](https://github.com/restlet/restlet-framework-java/issues/146), [#241](https://github.com/restlet/restlet-framework-java/issues/241), [#262](https://github.com/restlet/restlet-framework-java/issues/262), [#283](https://github.com/restlet/restlet-framework-java/issues/283), [#285](https://github.com/restlet/restlet-framework-java/issues/285), [#298](https://github.com/restlet/restlet-framework-java/issues/298), [#327](https://github.com/restlet/restlet-framework-java/issues/327), [#333](https://github.com/restlet/restlet-framework-java/issues/333), [#394](https://github.com/restlet/restlet-framework-java/issues/394), [#415](https://github.com/restlet/restlet-framework-java/issues/415), [#419](https://github.com/restlet/restlet-framework-java/issues/419), [#423](https://github.com/restlet/restlet-framework-java/issues/423), [#488](https://github.com/restlet/restlet-framework-java/issues/488), [#507](https://github.com/restlet/restlet-framework-java/issues/507), [#910](https://github.com/restlet/restlet-framework-java/issues/910), [#951](https://github.com/restlet/restlet-framework-java/issues/951), [#988](https://github.com/restlet/restlet-framework-java/issues/988), [#993](https://github.com/restlet/restlet-framework-java/issues/993), [#1179](https://github.com/restlet/restlet-framework-java/issues/1179), [#1261](https://github.com/restlet/restlet-framework-java/issues/1261), [#1267](https://github.com/restlet/restlet-framework-java/issues/1267), [#1319](https://github.com/restlet/restlet-framework-java/issues/1319), [#1345](https://github.com/restlet/restlet-framework-java/issues/1345), [#1379](https://github.com/restlet/restlet-framework-java/issues/1379). Many have an empty or very short body, so ask the reporter.

## F. Not Restlet defects (usage or by design)
[#923](https://github.com/restlet/restlet-framework-java/issues/923) (`getCredentialsCookie` re-issues the cookie on purpose: sliding expiry; reviewed in the earlier design notes, re-checked at `CookieAuthenticator.java:277`), [#819](https://github.com/restlet/restlet-framework-java/issues/819) (variables undecoded by design), [#1302](https://github.com/restlet/restlet-framework-java/issues/1302) (`Accept-Ranges` overwritten by `RangeService`; workaround accepted), [#1368](https://github.com/restlet/restlet-framework-java/issues/1368) (redirect semantics), [#1398](https://github.com/restlet/restlet-framework-java/issues/1398) (`language` is the default tunnel parameter), [#1367](https://github.com/restlet/restlet-framework-java/issues/1367) (JVM entropy).
