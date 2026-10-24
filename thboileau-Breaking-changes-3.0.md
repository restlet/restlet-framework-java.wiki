# Restlet 3.0: candidate topics that may introduce breaking changes

> **Working notes, not an official Restlet position.** Prepared by @thboileau with AI assistance (Claude) from the open issues (snapshot 2026-10-23) and a read of the `2.7` and `3.0` sources. Verdicts come from reading the code and were **not run**: write a failing test before acting on any item.

Index: [thboileau section](wiki/thboileau-Index)

Merged with earlier design notes (cookie authenticator review, HTTP standards gap analysis, converter selection, type conversions, explicit registration, modular extensions); where the two analyses disagreed, the more detailed code reading is kept and the difference is stated.
Source: 278 open issues (GitHub, fetched 2026-10-23), 178 of them analysed against the 2.7 and 3.0 code.
Reading guide: **B** = breaking if done as described. **A** = can be done additively (non-breaking) in 2.7. Effort S/M/L.
Evidence file:line refers to the 3.0 tree unless noted. The verdicts are model-generated, produced from quick greps. Spot-check before acting on one.

## Summary of themes (suggested priority)

| # | Theme | Standard | Issues | Why it belongs in 3.0 |
|---|-------|----------|--------|-----------------------|
| 1 | URI normalization and routing | RFC 3986 | 510, 436, 238, 819, 1010, 145, 450, 475 | Default matching and decoding behaviour changes |
| 2 | Preconditions, ranges, caching | RFC 9110 §13-14, RFC 9111 | 129, 65, 262, 100, 87, 117, 511, 745 | ServerResource flow and `Conditions` contract |
| 3 | Cookies | RFC 6265 / 6265bis | 1334, 554, 927 (+SameSite, prefixes) | Emitted headers change (drop RFC 2109 Version/Comment) |
| 4 | Header model, CORS | RFC 9110 §5-8, 7239, 8288, 9530, Fetch | 1198, 1062, 1184, 563, 850, 306 (+Forwarded, Vary: Origin) | Raw-header precedence, case-insensitivity, RFC 8187 |
| 5 | Extensible enumerations | n/a (design) | 187, 195, 574 | `Dimension`, `Verifier.RESULT_*` as closed enums or ints |
| 6 | Converters: errors and generics | RFC 9110 §15, RFC 9457 | 331, 382, 365, 924, 817, 861, 807, 709 | Converter SPI (`Class` → `Type`), 415 vs 400, null vs exception |
| 6b | Converters: selection, scoring, configuration | RFC 6838/6839 | 255, 291, 699, 1185 (+1009, 924) | [#1185](https://github.com/restlet/restlet-framework-java/issues/1185) is a small bug fix; priority/weight/media types are additive; the SPI break is bundled (see umbrella) |
| 7 | Resource model and API symmetry | n/a (design) | 455, 1121, 719, 588, 41, 472, 1009 | Lifecycle, attributes, `Enroler` signature |
| 8 | Authentication | RFC 9110 §11, 7617, 4559 | 435, 588, 1455, 191, 1086, 466/467, 354 | `Realm` ↔ challenge link, Basic charset |
| 9 | TLS defaults and connectors | RFC 8446, 5280, 9112 | 1022, 1397, 380, 123, 401, 815, 968 | Secure-by-default changes behaviour for legacy peers |
| 10 | HTTP semantics gaps | RFC 9110/9112 | 429, 363, 711, 670, 1205, 79, 89, 70 | Server pipeline (Netty) behaviour |
| 11 | Reflection, dynamic loading, GraalVM | n/a (design) | 782, 1009, 257, 358, 924 | Own `META-INF/services` loader + `loadClass`; fix = `ServiceLoader`, providers, per-application registries |

---

## 1. URI normalization and routing (RFC 3986)

| Issue | What | 3.0 status | B/A | Effort | Proposal |
|---|---|---|---|---|---|
| [#510](https://github.com/restlet/restlet-framework-java/issues/510) Automatically normalize URIs | `Reference.normalize()` exists but Router/Context never call it | reproducible | **B** | M | Opt-in in 2.7, default on in 3.0 |
| [#436](https://github.com/restlet/restlet-framework-java/issues/436) Routers work with "/" missing or present | Router default `MODE_EQUALS` (`Router:142`), strict pattern | reproducible | **B** if default changes | M | Add "ignore trailing slash" flag, make it the default in 3.0 |
| [#238](https://github.com/restlet/restlet-framework-java/issues/238) Redirector does not normalize target | `Redirector.java:208-219` | reproducible | A (small behaviour change) | S | `normalize()` on resolved target |
| [#819](https://github.com/restlet/restlet-framework-java/issues/819) `%3A` in route variables | Variables are returned undecoded by design | reproducible | **B** if decoding changes | S | Document, or opt-in decoding |
| [#1010](https://github.com/restlet/restlet-framework-java/issues/1010) `Resource.getAttribute` decode? | `Resource.java:245` has no decode variant | reproducible | A overload / **B** if default changes | S | Overload `getAttribute(name, decode)` |
| [#145](https://github.com/restlet/restlet-framework-java/issues/145) URI escaping | `Reference.encode/decode` not audited per component | unclear | **B** if defaults change | M | Audit against 3986 per component (path/query/fragment) |
| [#450](https://github.com/restlet/restlet-framework-java/issues/450) Order-independent query templates | `Template` single ordered regex | reproducible | A | L | New query matching phase |
| [#475](https://github.com/restlet/restlet-framework-java/issues/475) URI Template RFC 6570 | `Template` supports only `{name}` | reproducible | A (new class) | L | Opt-in expansion levels 1-4 |
| [#594](https://github.com/restlet/restlet-framework-java/issues/594), [#249](https://github.com/restlet/restlet-framework-java/issues/249), [#429](https://github.com/restlet/restlet-framework-java/issues/429), [#580](https://github.com/restlet/restlet-framework-java/issues/580), [#742](https://github.com/restlet/restlet-framework-java/issues/742), [#76](https://github.com/restlet/restlet-framework-java/issues/76), [#1014](https://github.com/restlet/restlet-framework-java/issues/1014) | Matrix param setters; IRI (RFC 3987); `OPTIONS *`; relative Content-Location; NPE on `http:///`; relative file URI; StackOverflow on long URLs | reproducible | A | S-M | see `bugs-2.7-3.0.md` |

## 2. Conditional requests, ranges and caching (RFC 9110 §13-14, RFC 9111)

| Issue | What | B/A | Effort | Proposal |
|---|---|---|---|---|
| [#129](https://github.com/restlet/restlet-framework-java/issues/129) Precondition checks should honour set status | `ServerResource.java:288-295` overwrites any status already set | **B** | S | Skip or honour a status set before `doConditionalHandle` |
| [#65](https://github.com/restlet/restlet-framework-java/issues/65) Allow extension of preconditions | `Conditions.getStatus` called directly (`ServerResource.java:288`) | A with a protected hook / **B** if signature changes | S | Protected hook |
| [#262](https://github.com/restlet/restlet-framework-java/issues/262) Conditional PUT does a GET twice | `ServerResource.java:246-262` | A | S | Cache `RepresentationInfo` |
| [#100](https://github.com/restlet/restlet-framework-java/issues/100) Client-side conditional writes | Conditions only evaluated server-side | A | S | Auto `If-Match`/`If-Unmodified-Since` in `ClientResource` |
| [#87](https://github.com/restlet/restlet-framework-java/issues/87), [#117](https://github.com/restlet/restlet-framework-java/issues/117) Caching (filter, Tag-based 304) | No cache service in core | A | L / M | Optional `CacheFilter` (RFC 9111) |
| [#511](https://github.com/restlet/restlet-framework-java/issues/511) Multiple ranges | `RangeFilter.java:60-61,107-110` logs "not supported" | A | L | multipart/byteranges (RFC 9110 §14.6) |
| [#745](https://github.com/restlet/restlet-framework-java/issues/745) `no-cache="field"` double quoting | `CacheDirective.java:162` + `HeaderWriter.java:161-164` | A (header output changes) | S | Store raw value, quote only in writer |

## 3. Cookies (RFC 6265)

| Issue | What | B/A | Effort |
|---|---|---|---|
| [#1334](https://github.com/restlet/restlet-framework-java/issues/1334) `Max-Age` is quoted | `CookieSettingWriter.java:94` (`appendValue` quotes when version != 0) | **B** (emitted headers change) | S |
| [#927](https://github.com/restlet/restlet-framework-java/issues/927) Connectors influence `CookieSetting` | Different writers per connector; only Netty remains in 3.0, so may be moot | A | M |
| [#923](https://github.com/restlet/restlet-framework-java/issues/923) `getCredentialsCookie` always new | **By design** (reviewed in the earlier notes, confirmed at `CookieAuthenticator.java:277`): it reads the *response* settings, so the cookie is re-issued on each authenticated request (sliding expiry). Close with an explanation | n/a | n/a |
| [#554](https://github.com/restlet/restlet-framework-java/issues/554) Login redirect does not stop the filter | `authenticated()` returns CONTINUE after `attemptRedirect` (`logout()` does STOP). Valid by code reading, not run | A | S |
| [#21](https://github.com/restlet/restlet-framework-java/issues/21) Cookie manager filter, [#838](https://github.com/restlet/restlet-framework-java/issues/838) client IP in encrypted cookie | Proposed "close as not planned" in the topics notes | n/a | n/a |
| [#837](https://github.com/restlet/restlet-framework-java/issues/837) CookieAuthenticator docs | truncated Javadoc | A | S |
| *(no ticket)* `SameSite`, `Partitioned` (CHIPS), `__Host-`/`__Secure-` prefixes (RFC 6265bis) | Not supported anywhere. `SameSite` has the most practical effect, since browsers default to `Lax` | A | S-M |
| *(no ticket)* Request `Cookie` parsing | Accepts `,` as a separator; RFC 6265 §5.4 uses `;` only. `Expires` read in two formats only (RFC 6265 §5.1.1 is lenient) | **B** (stricter parsing) | S |
| *(no ticket)* `CookieAuthenticator` hardening | Credentials cookie has no `Secure`/`SameSite`; the encrypted payload holds the secret; `timeIssued` is parsed but never checked, so server-side expiry relies on the client-controlled `maxCookieAge` | **B** if defaults change | M |

3.0 proposal: drop RFC 2109/2965 (`Version`, `Comment`, `Discard`, `$Version/$Path/$Domain` in the request header, quoted values) and write only RFC 6265 `Set-Cookie`, with a single shared writer that emits `Max-Age` and `Expires` together. This is the real breaking change. Source: the earlier design notes §2.2.

## 4. Header model (RFC 9110 §5-8, RFC 8187)

| Issue | What | B/A | Effort |
|---|---|---|---|
| [#1198](https://github.com/restlet/restlet-framework-java/issues/1198) Set HTTP headers by key/value | `HeaderUtils.java:541-546` ignores/warns on standard headers set via `getHeaders()` | **B** (raw headers win over API values) | M |
| [#1261](https://github.com/restlet/restlet-framework-java/issues/1261) Header names case-insensitive | Topics notes say Done (grep only); my audit found `ReferenceUtils` reading `X-Forwarded-*` without `ignoreCase` – recheck | A | S |
| [#1062](https://github.com/restlet/restlet-framework-java/issues/1062) Non-ASCII in `Content-Disposition` | No `filename*` (RFC 8187) in `DispositionWriter/Reader` | A | M |
| [#1184](https://github.com/restlet/restlet-framework-java/issues/1184) `Warning` header parsing | `WarningReader.java:50-52`; Warning is obsolete in RFC 9111 | A (consider dropping) | S |
| [#563](https://github.com/restlet/restlet-framework-java/issues/563), [#850](https://github.com/restlet/restlet-framework-java/issues/850), [#306](https://github.com/restlet/restlet-framework-java/issues/306), [#295](https://github.com/restlet/restlet-framework-java/issues/295), [#304](https://github.com/restlet/restlet-framework-java/issues/304) | Common headers; RFC 6585 statuses 428/431/511; `appendHostPort`; HSTS; Memento (RFC 7089) | A | S |
| *(no ticket)* Missing standards (from the earlier design notes §2.1) | `Forwarded` (RFC 7239; only weak `X-Forwarded-*`, see [#1385](https://github.com/restlet/restlet-framework-java/issues/1385)); `Link` (RFC 8288); `Content-Digest`/`Repr-Digest` (RFC 9530; only `Content-MD5`, removed from RFC 9110); `Prefer`/`Preference-Applied` (RFC 7240, also [#187](https://github.com/restlet/restlet-framework-java/issues/187)); security headers (CSP, Referrer-Policy, `X-Content-Type-Options`, Permissions-Policy, `Cross-Origin-*`); `Pragma/Trailer/Transfer-Encoding/TE/Upgrade` "future version"; status codes 308, 421, 422, 426, 428, 431, 451, 511 (to recheck by grep) | A | S each |
| *(no ticket)* Obsolete but still emitted/parsed | `Set-Cookie2`, `Warning` (obsoleted by RFC 9111/6265): deprecate in 3.0 | **B** (removal) | S |

### 4b. CORS (Fetch standard)
- *(no ticket, probable real bug)* `Vary: Origin` is not added when `Access-Control-Allow-Origin` echoes the request origin, so a shared cache can serve one origin's response to another. Fix in `CorsResponseHelper`, A, S.
- Origin matching is exact or `*` only: add patterns (`https://*.example.com`) or a predicate. A, S.
- `Allow-Headers/Allow-Methods: *` with credentials must be rejected (not checked). `Access-Control-Max-Age` only via `CorsService.setMaxAge`.
- [#1088](https://github.com/restlet/restlet-framework-java/issues/1088) (custom CORS headers dropped) is a duplicate of [#1198](https://github.com/restlet/restlet-framework-java/issues/1198); [#216](https://github.com/restlet/restlet-framework-java/issues/216) is done.
- Not run: confirm with a failing test before opening a ticket.

## 5. Extensible enumerations

- [#187](https://github.com/restlet/restlet-framework-java/issues/187) `Dimension` is a closed enum (no `PREFER`, no arbitrary header, RFC 7240): **B** to replace by a class, A to add values.
- [#195](https://github.com/restlet/restlet-framework-java/issues/195) "Reconsider usage of enumerations": general pattern (interface + standard enum, like `CopyOption`). **B**, L.
- [#574](https://github.com/restlet/restlet-framework-java/issues/574) `Verifier.RESULT_*` int constants (`Verifier.java:22-31`): **B** (return type of `verify`), L.

Recommendation: do it as a single "enum policy" decision in 3.0, not per issue.

## 6. Converters, errors and entities

| Issue | What | B/A | Effort |
|---|---|---|---|
| [#331](https://github.com/restlet/restlet-framework-java/issues/331) Don't wrap converter errors in a generic 415 | `Resource.java:815` still does `catch (Exception e)` → 415 (re-checked). The topics notes mark it DONE, but that refers only to `IOException` being declared on `ConverterService` in 2013 | **B** (client-visible status) | M |
| [#382](https://github.com/restlet/restlet-framework-java/issues/382) No details from converter exceptions | `StatusService.toStatus` (3.0:328) | A | M |
| [#365](https://github.com/restlet/restlet-framework-java/issues/365) Error representation conversion (RFC 9457 problem details) | `StatusService` does not convert an error object | A | M |
| [#924](https://github.com/restlet/restlet-framework-java/issues/924) / [#817](https://github.com/restlet/restlet-framework-java/issues/817) `ConverterHelper` uses `Class` not `Type` (generics) | `ConverterHelper.java:75,106,115` | **B** (SPI change) | L |
| [#861](https://github.com/restlet/restlet-framework-java/issues/861) Empty request entity → null vs empty object | converter invocation | **B** | M |
| [#807](https://github.com/restlet/restlet-framework-java/issues/807) `ClientResource.post` variant selection | picks variant from Accept, not from entity | **B** | M |
| [#709](https://github.com/restlet/restlet-framework-java/issues/709) Throw when an entity is already consumed | `Representation.java:296-333` returns null | **B** (null → exception) | M |
| [#433](https://github.com/restlet/restlet-framework-java/issues/433) DecoderService on unsupported encoding | `Decoder.decode` (3.0:121-142) silently passes through; should be 415 | A (behaviour fix) | S |

### 6b. Converter selection, scoring and configuration (merged with the earlier design notes)

Category 6 above covers what happens *after* a converter is chosen. [#255](https://github.com/restlet/restlet-framework-java/issues/255), [#291](https://github.com/restlet/restlet-framework-java/issues/291), [#699](https://github.com/restlet/restlet-framework-java/issues/699) and [#1185](https://github.com/restlet/restlet-framework-java/issues/1185) are about *how a converter is chosen and configured*. The detailed design note is the earlier design notes (code read, not run). Its main findings, which correct an earlier draft:

- **Selection today:** `ConverterUtils.getBestHelper(...)` calls `score(...)` on every helper of the global `Engine.getRegisteredConverters()` and keeps the highest, with a strict `>`. A tie goes to the first registered helper, i.e. classpath order ([#358](https://github.com/restlet/restlet-framework-java/issues/358)). Scores are hard-coded floats with no shared scale: Jackson and Gson both return 0.8 for compatible JSON, and Jackson returns 0.5 for *any* object on the write side, so it is a universal fallback that any converter scoring above 0.5 beats.
- **[#1185](https://github.com/restlet/restlet-framework-java/issues/1185) is confirmed in 3.0 and is a small bug, not a breaking change.** `APPLICATION_ALL_JSON.includes(application/vnd.x+json)` is true, but `APPLICATION_JSON.isCompatible(application/vnd.x+json)` is false, and `JacksonConverter` (also Gson/Json) only tests the second. Fix: also test `APPLICATION_ALL_JSON` in `isCompatible` (same question for `application/*+xml`, not checked). Note: this changes selection for existing apps (a custom converter that wins today for `vnd+json` may lose), so mention it in `changes.md`.
- **[#699](https://github.com/restlet/restlet-framework-java/issues/699) symptom has changed in 3.0:** `isCompatible` rejects `text/plain`, so Jackson scores -1 and is not selected at all (not run). What the reporter needs is a configurable media-type mapping ("treat text/plain as JSON"), not a Smile/JSON ordering fix.
- **[#255](https://github.com/restlet/restlet-framework-java/issues/255)** (set a score) and **[#291](https://github.com/restlet/restlet-framework-java/issues/291)** (configure converters) are real gaps: `JacksonConverter.isCompatible` checks 7 fixed `VariantInfo` constants, duplicated in `getVariants` and `updatePreferences`, so a media type can only be added by subclassing.

**Recommended path, mostly non-breaking** (third-party `ConverterHelper` subclasses exist, and weights must be applied in `ConverterUtils`, outside `score()`):

| Step | What | B/A |
|---|---|---|
| 1 | Bug fix: JSON converters accept `application/*+json` ([#1185](https://github.com/restlet/restlet-framework-java/issues/1185)), with a test using a competing converter scoring above 0.5 | A (behaviour note) |
| 2 | `ConverterHelper#getPriority()` as tie-breaker, plus `scoreWeight` applied in `ConverterUtils` (a -1 stays -1), with a documented score table ([#255](https://github.com/restlet/restlet-framework-java/issues/255)) | A |
| 3 | Mutable set of supported media types for the JSON-family converters, used by `isCompatible`, `getVariants`, `updatePreferences` ([#699](https://github.com/restlet/restlet-framework-java/issues/699), most of [#291](https://github.com/restlet/restlet-framework-java/issues/291)) | A |
| 4 | Pluggable selector `ConverterService.setSelector(...)`, only if 2-3 prove insufficient | A (new concept) |
| 5 | Per-application converter list, `Type` signatures and discovery change, as **one** SPI break | **B**, see "Converter and engine SPI: one break" below |

Open: the equal-score rule must be explicit (priority, then registration order); XML `+xml` matching was not checked.


## 7. Resource model and API symmetry

- [#455](https://github.com/restlet/restlet-framework-java/issues/455) Stateless resources: per-call instantiation by design (`Resource` Javadoc 69-71). **B**, L. Probably an optional model or wontfix.
- [#1121](https://github.com/restlet/restlet-framework-java/issues/1121) `get/setAttribute` asymmetry between request and response (`Resource.java:574` vs `:612`): **B** if aligned; add explicit request/response variants.
- [#719](https://github.com/restlet/restlet-framework-java/issues/719) `ClientResource.handleInbound` returns null after `doError` (`ClientResource.java:1046-1060`): small **B**.
- [#588](https://github.com/restlet/restlet-framework-java/issues/588) `Enroler.enrole(ClientInfo)` has no access to `Request`: add a default overload (A), **B** if the signature is replaced.
- [#41](https://github.com/restlet/restlet-framework-java/issues/41) Lifecycle states beyond `isStarted/isStopped` (`Restlet.java:324/333`): A as additive enum.
- [#1009](https://github.com/restlet/restlet-framework-java/issues/1009) Direct converter/connector config in Java: 3.0 roadmap checklist, **B** (removes engine magic discovery).
- [#472](https://github.com/restlet/restlet-framework-java/issues/472) "Enhance ServerResource design" and [#458](https://github.com/restlet/restlet-framework-java/issues/458), [#459](https://github.com/restlet/restlet-framework-java/issues/459), [#222](https://github.com/restlet/restlet-framework-java/issues/222), [#254](https://github.com/restlet/restlet-framework-java/issues/254): umbrella items without content, so close or re-scope.

## 8. Authentication (RFC 9110 §11, RFC 7617, RFC 4559)

- [#435](https://github.com/restlet/restlet-framework-java/issues/435) `Realm` has no link to the `realm` string of `ChallengeRequest/Response`: **B** if `Realm` is reshaped (`security.Realm`).
- [#1455](https://github.com/restlet/restlet-framework-java/issues/1455) Basic auth charset: the server emits `charset="UTF-8"` but decoding stays ISO-8859-1 (`HttpBasicHelper.java:53-66,154`): partial bug, A.
- [#191](https://github.com/restlet/restlet-framework-java/issues/191) Multiple challenges in `WWW-Authenticate`: verify `HeaderReader`, A.
- [#1086](https://github.com/restlet/restlet-framework-java/issues/1086) Authorization without a scheme is rejected per RFC: keep.
- [#466](https://github.com/restlet/restlet-framework-java/issues/466) SPNEGO / [#467](https://github.com/restlet/restlet-framework-java/issues/467) NTLM: new extension, A. Propose wontfix for NTLM.
- [#483](https://github.com/restlet/restlet-framework-java/issues/483) default realms, [#354](https://github.com/restlet/restlet-framework-java/issues/354) SecretVerifier expiry: A.

## 9. TLS defaults and connectors

- [#1022](https://github.com/restlet/restlet-framework-java/issues/1022) Secure default protocols/ciphers: **B** (legacy peers). Modern JDKs mostly cover it.
- [#1397](https://github.com/restlet/restlet-framework-java/issues/1397) Default `SunX509` trust/key manager algorithm (`DefaultSslContextFactory.java:243,687`): **B**, S. Use `getDefaultAlgorithm()` (PKIX).
- [#380](https://github.com/restlet/restlet-framework-java/issues/380) `SSLParameters` (SNI, endpoint identification, ALPN): A.
- [#123](https://github.com/restlet/restlet-framework-java/issues/123) 413/414 limits (+ [#687](https://github.com/restlet/restlet-framework-java/issues/687) incoming entity limit): A opt-in. Defaults would be **B**.
- [#401](https://github.com/restlet/restlet-framework-java/issues/401) `nonProxyHosts`, [#815](https://github.com/restlet/restlet-framework-java/issues/815) per-call connector config, [#968](https://github.com/restlet/restlet-framework-java/issues/968) `ClientResource` as `AutoCloseable`: A.

## 10. HTTP semantics gaps in the server pipeline (Netty in 3.0)

- [#429](https://github.com/restlet/restlet-framework-java/issues/429) `OPTIONS *` (RFC 9110 §9.3.7): not handled. A, M.
- [#363](https://github.com/restlet/restlet-framework-java/issues/363) `100-continue`: fixed in 3.0 (`NettyServerHandler.java:109-113`), missing in 2.7. Backport candidate.
- [#700](https://github.com/restlet/restlet-framework-java/issues/700), [#711](https://github.com/restlet/restlet-framework-java/issues/711) Provisional/102 responses: resource-controlled interim responses are not supported in 3.0. Close [#711](https://github.com/restlet/restlet-framework-java/issues/711) (102 is deprecated).
- [#670](https://github.com/restlet/restlet-framework-java/issues/670) Custom `StatusService` not invoked when writing the entity fails: headers are already committed, so document it or buffer.
- [#1205](https://github.com/restlet/restlet-framework-java/issues/1205) HTTP/1.0 version exposure, [#79](https://github.com/restlet/restlet-framework-java/issues/79) disconnect detection, [#89](https://github.com/restlet/restlet-framework-java/issues/89) SSE/streaming, [#70](https://github.com/restlet/restlet-framework-java/issues/70) TRACE: A.

## 11. Reflection, dynamic class loading and GraalVM native-image ([#782](https://github.com/restlet/restlet-framework-java/issues/782), [#1009](https://github.com/restlet/restlet-framework-java/issues/1009), [#257](https://github.com/restlet/restlet-framework-java/issues/257), [#358](https://github.com/restlet/restlet-framework-java/issues/358))

Merged with the earlier design notes and the earlier design notes, which are more precise than an earlier draft. No open issue mentions GraalVM and the repo has no native-image metadata. Nothing has been built with `native-image` yet, so every statement below comes from reading the code.

**[#782](https://github.com/restlet/restlet-framework-java/issues/782)** (Jackson pulls many dependencies; 2013, label *Version: 3.0*) suggests replacing `import`s by `Class.forName`. The notes explain why that is the wrong fix:
- it is invisible to native-image static analysis (needs `reflect-config.json`, and fails only at run time);
- it does not fix JPMS: `requires` on an absent module fails regardless of how classes are loaded;
- it does not fix the real defect: `JacksonRepresentation` public signatures still mention the optional types (CSV leaks into the API: `getCsvSchema()`, `setCsvSchema(CsvSchema)`, `createCsvSchema(CsvMapper)`).

**What the 3.0 code does (checked):**

| Mechanism | Where | Native-image impact |
|---|---|---|
| Own discovery loader: reads `META-INF/services/*` and does `loadClass(name).getDeclaredConstructor().newInstance()` | `Engine.java` `registerHelpers/registerHelper` (~l.775-860) | Descriptor files need resource registration, helper classes need reflection registration. The default zero-config mode is not native-image friendly |
| No `java.util.ServiceLoader`; core `module-info` has no `uses`; the `provides` in `ext.jackson` is ignored by the engine | `module-info.java` | JPMS metadata and runtime discovery out of sync |
| **Reflection-free path already exists:** `new Engine(false)` skips discovery, and the public `registerDefaultConnectors/Converters/Protocols/Authentications()` plus the mutable `getRegistered*()` lists allow fully explicit setup | `Engine` | Works for GraalVM. Needs documentation (this is what remains of [#257](https://github.com/restlet/restlet-framework-java/issues/257)) |
| `Class.forName`/`loadClass` by name: `EngineClassLoader`, `Engine.loadClass`, logger facade (`org.restlet.engine.loggerFacadeClass`), `SslUtils.java:150` | see file list | Config-driven names need reflection config. `Http3Availability` is only a probe |
| Annotation-driven resources (`getMethods`, `getAnnotations`, generic `Type` inspection) | `AnnotationUtils`, `AnnotationInfo` | Users must register resource classes, or a build-time processor is needed |
| `java.lang.reflect.Proxy` for typed client interfaces | `ClientResource.java:1851` | Needs `proxy-config.json` per interface |
| Static singleton: `new Engine(...)` assigns `instance` in its constructor | `Engine` | Also relevant to the [#1370](https://github.com/restlet/restlet-framework-java/issues/1370) class-init deadlock (not verified that it disappears) |

**[#1009](https://github.com/restlet/restlet-framework-java/issues/1009) checklist is doubtful:** its ticked item "add `Application#converters/authenticators`" has no counterpart in 3.0: `Application` only has the `ConverterService`, and `ConverterService`/`ConverterUtils` still iterate the global `Engine` list (5 call sites). `Component.getClients()/getServers()` list protocols; the helper is found through `Engine.createHelper(...)`. To confirm with whoever ticked it (maybe an unmerged branch).

**Proposed pattern for optional dependencies ([#782](https://github.com/restlet/restlet-framework-java/issues/782)):**
1. One internal `ObjectMapperProvider` SPI per format (JSON in the core jar; Smile, YAML, XML, CSV in providers), found with real `ServiceLoader` (supported by native-image at build time; not yet verified on this project).
2. Phase 1: one artifact, format jars `<optional>true</optional>`, `requires static` in `module-info`, loader catches `ServiceConfigurationError`/`NoClassDefFoundError` and skips that provider. Phase 2 (if wanted): one artifact per format.
3. `JacksonConverter` builds variants and preferences from the providers present.
4. CSV is the breaking part: move accessors to a `JacksonCsvRepresentation<T>` subclass, or keep CSV as a normal dependency and make only Smile/YAML/XML optional (no break).
5. Likely droppable: `jaxb-annotations` and `jsonSchema` (no import found under `src/main`, to confirm).
6. Open: behaviour of `requires static` + service binding on the module path, the `ext.openapi` module requiring Jackson 2 while `ext.jackson` uses `tools.jackson` (Jackson 3), and whether outside code uses `getCsvSchema()`.

**Why it is a 3.0 topic:** moving discovery to `ServiceLoader` (with `uses` in the core `module-info`, and `new Engine(false)` kept) changes `Engine.registerHelper(...)`; per-application registries change `ConverterService`/`ConverterUtils` signatures; deprecating the pluggable classloader is **B**.

**Next step (cheap, reliable):** build a minimal 3.0 server with `native-image` and the tracing agent to get the real list of reflection needs, then open a "GraalVM native-image support" issue linked to [#782](https://github.com/restlet/restlet-framework-java/issues/782), [#1009](https://github.com/restlet/restlet-framework-java/issues/1009), [#924](https://github.com/restlet/restlet-framework-java/issues/924).

## Converter and engine SPI: one break (umbrella)

Four notes ask to "design together": `design_converter_selection`, `design_type_conversions`, `design_explicit_registration`, `design_modular_extensions`. They all change `ConverterHelper`/`ConverterService`/`ConverterUtils`. Proposed order, so third-party code breaks only once:

| Phase | Content | Issues | B/A |
|---|---|---|---|
| 0. Tests first | Failing tests: `@Put void p(List<Foo>)`, generic `@Get <T> T`, client `get` of `List<Foo>` (Jackson and Gson), `vnd+json` with a competing converter, text/plain JSON, JSON-only classpath/module path | [#817](https://github.com/restlet/restlet-framework-java/issues/817), [#426](https://github.com/restlet/restlet-framework-java/issues/426), [#1185](https://github.com/restlet/restlet-framework-java/issues/1185), [#699](https://github.com/restlet/restlet-framework-java/issues/699), [#782](https://github.com/restlet/restlet-framework-java/issues/782) | n/a |
| 1. Bug fixes (2.7 and 3.0) | `*+json` in `isCompatible`; cookie quoting; login-redirect STOP; `Vary: Origin` | [#1185](https://github.com/restlet/restlet-framework-java/issues/1185), [#1334](https://github.com/restlet/restlet-framework-java/issues/1334), [#554](https://github.com/restlet/restlet-framework-java/issues/554) | A |
| 2. Additive features | converter priority and score weight; configurable media types; `Engine(false)` documented | [#255](https://github.com/restlet/restlet-framework-java/issues/255), [#291](https://github.com/restlet/restlet-framework-java/issues/291), [#699](https://github.com/restlet/restlet-framework-java/issues/699), [#257](https://github.com/restlet/restlet-framework-java/issues/257) | A |
| 3. The single SPI break (3.0) | `Type` instead of `Class` in `ConverterHelper`/`Service`/`Utils`/`Resource.toObject` (`Class<?>` is a `Type`, so callers keep compiling; overriders break); `Type`-preserving `MethodAnnotationInfo` (replaces the erasure in `AnnotationInfo.getTypeClass`); per-application converter/authenticator lists; per-component connectors (needs a helper factory design); engine discovery on `ServiceLoader`; `JacksonRepresentation` takes a `Type`/`JavaType` | [#924](https://github.com/restlet/restlet-framework-java/issues/924), [#817](https://github.com/restlet/restlet-framework-java/issues/817), [#426](https://github.com/restlet/restlet-framework-java/issues/426), [#928](https://github.com/restlet/restlet-framework-java/issues/928), [#1009](https://github.com/restlet/restlet-framework-java/issues/1009), [#358](https://github.com/restlet/restlet-framework-java/issues/358), [#257](https://github.com/restlet/restlet-framework-java/issues/257), [#782](https://github.com/restlet/restlet-framework-java/issues/782) | **B** |
| 4. Client side | `ClientResource.get(Type)` overloads; decide [#1520](https://github.com/restlet/restlet-framework-java/issues/1520) now so it accepts a `Type` from the start | [#1520](https://github.com/restlet/restlet-framework-java/issues/1520) | A |
| 5. Docs | `changes.md` (breaking), migration guide for third-party converters, running without discovery | [#1009](https://github.com/restlet/restlet-framework-java/issues/1009) | n/a |

Related fixes that depend on a clear conversion contract (empty entity, null `Variant`, `Representation` as target): [#861](https://github.com/restlet/restlet-framework-java/issues/861), [#807](https://github.com/restlet/restlet-framework-java/issues/807), [#567](https://github.com/restlet/restlet-framework-java/issues/567), [#1312](https://github.com/restlet/restlet-framework-java/issues/1312), [#382](https://github.com/restlet/restlet-framework-java/issues/382), [#365](https://github.com/restlet/restlet-framework-java/issues/365), [#251](https://github.com/restlet/restlet-framework-java/issues/251), [#367](https://github.com/restlet/restlet-framework-java/issues/367).
Open design choices recorded in the notes: copy-on-create vs live view of the engine list, `ClientResource` outside any `Application`, the `Class` getter on `JacksonRepresentation`, wildcards/arrays in `Type`, unresolved `<T>` on interfaces ([#426](https://github.com/restlet/restlet-framework-java/issues/426)) probably unsupported.


## Not covered here
Extension-related issues and obsolete ones: see `obsolete-issues.md`. Items marked "unclear" in the tables still need a concrete reproduction.
