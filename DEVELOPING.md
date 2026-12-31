# Developing & integrating

This document covers `govdata-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`govdata`) and a typed API client
(`GovDataClient`) for the [GovData CKAN Action API](https://www.govdata.de/)
(`ckan.govdata.de`).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed CKAN envelope, search result and parameter objects, plus a generic `action` escape hatch.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.
- **Read-only, no auth** — only CKAN read actions are wrapped; no key required.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
govdata --help
```

## Library usage

```ts
import { GovDataClient, GovDataError, countDatasets, listFiles } from "@maschinenlesbar.org/govdata-cli";

const client = new GovDataClient(); // defaults to https://ckan.govdata.de

const hits = await client.packageSearch({ q: "Haushalt", rows: 5 });
const dataset = await client.packageShow(hits.results[0]!.id as string);
const orgs = await client.organizationList();

// Generic escape hatch for any read action:
const tags = await client.action<string[]>("tag_list", { query: "energie" });

try {
  await client.packageShow("does-not-exist");
} catch (err) {
  if (err instanceof GovDataError) console.error(err.message);
}

// The skills' use cases, with their traps built in (see "MCP server" below): counts folded over a
// format's two spellings and sorted; the files of matching datasets with each link's kind and its
// own licence (an empty search is status "empty", not an exception).
const formats = await countDatasets(client, { query: "Radverkehr", facets: ["format"] });
const csv = await listFiles(client, { query: "Haushalt", format: "CSV", limit: 5 });
```

### Client options

```ts
new GovDataClient({
  baseUrl: "https://ckan.govdata.de",
  timeoutMs: 15_000,
  maxRetries: 3,              // 429 / 503 and resets are retried (Retry-After, else linear backoff)
  maxResponseBytes: 50 << 20, // reject responses larger than 50 MiB (0 = unlimited), any transport
  userAgent: "my-app/1.0",    // not blank; no control characters but tab; Latin-1 only
  transport: customTransport, // inject your own HTTP transport
  onWarning: (message) => console.warn(message), // an answer delivered changed (text replaced with U+FFFD)
  bigIntegerKeys: new Set(["serial"]), // members delivered as their exact literal, a string (`_version_` always)
});
```

Every optional field of the exported option and parameter types (`EngineOptions`,
`PackageSearchParams`, `ListParams`) is typed `?: T | undefined`, so a consumer compiled with
`exactOptionalPropertyTypes` can pass `{ baseUrl: process.env.GOVDATA_BASE_URL }`: an option
given as `undefined` means its default, as an omitted one does
(`packages/client/test/types.test.ts`). A JavaScript caller (or one passing parsed JSON) may
also give a method parameter as `null`, which means "not given" too; an engine option given as
`null` is refused (only `undefined` selects its default).

`userAgent` goes through `assertHeaderValue` (exported; the rule is `headerValueProblem`,
which `--user-agent` uses too): a blank value, a C0 control other than tab (CR/LF
included), DEL or a character above U+00FF throws `GovDataValidationError` at
construction, so it never reaches a custom transport as a forged header. Only `undefined`
selects the default `govdata-cli`. Should a transport call still be handed a header Node
cannot send, the default transport rejects with `GovDataNetworkError` `Invalid request: …`,
never a raw `TypeError`.

`baseUrl` is checked as given, before its trailing slashes are stripped, by the exported
`validateBaseUrl()` (the rule is `baseUrlProblem`, which `--base-url` uses too): a blank
value, whitespace around or in it or a control character (`new URL()` trims and drops
tab/newline silently, and `https://ckan.govdata.de/ ` would otherwise request `/%20/api/3/...`),
anything but an absolute http(s) URL, a query or fragment, a backslash (`A base URL cannot
contain a backslash (\); write "/" instead.`: WHATWG ends an http(s) authority there, so
`https://u:pw@a.example\@b.example` read as text names another host), a scheme not followed by
exactly `//` and the host (`http:host`, `http:/host`, `http:///host`, which WHATWG repairs
silently: `Expected an absolute http(s) URL ("https://" and the host).`), and a `%` in the user
name or password that doesn't start an escape (write a literal `%` as `%25`) all throw
`GovDataValidationError` `Invalid base URL: …` at construction — a configuration mistake, never a
`GovDataNetworkError`. Only `undefined` selects the default. Requests go to the base URL as the
WHATWG parser reads it (`new URL(baseUrl).href`, trailing slashes stripped): the host
lower-cased, a default port dropped, the path percent-encoded where WHATWG does it; a custom
transport and the messages see that spelling. `credentialsIn` reads the userinfo where WHATWG
does: after the slashes and backslashes a special scheme skips (`http:///u:pw@h`,
`https:\\u:pw@h`), up to a backslash too. Userinfo is allowed (sent as
Basic auth) and never quoted in a message. The CLI also redacts on output: `run.ts`
(`redactionFor`, `withRedactedOutput`) takes the exact userinfo of every URL argument
(`credentialsIn`, exported; a base URL is read as a URL however its scheme is typed,
`typedUrlCredentials`: missing, `alice:pw@host`, or mistyped, `http//alice:pw@host` with the
colon left out, whose userinfo is everything between the first slashes and the last `@`; the value of a `key=value` pair too, `--param id=<url>`, and its
percent-encoded form, as a request URL in an error echoes it) and replaces it with `***` in
everything it prints —
commander's usage errors, which echo rejected values (a `--base-url` with a query, an
excess argument), and its own messages (unknown command, a rejected `--param`) — so a
password with spaces, quotes, `#`, `?` or `/` is caught as well as an ordinary one. A URL
counts wherever it starts inside an argument (`urlsWithin`: each `://` found with indexOf, its
scheme by walking back, at most 64 per argument), since a query or an id is sent trimmed and a
refusal quotes it whole: a padded `" https://u:pw@host"`, one after a dash, inside a phrase or
an `--fq` filter reached the request URL of an error record and the refusals. Only
a URL with a scheme counts (a bare `a:b@c` is a dataset id, a search text or
a User-Agent as often as a credential), except as the `--base-url` value, where a
`user:password@host` without its scheme is still a credential. The log replaces it in each record's *message*, before the record is cut and escaped, and
writes it to the raw stderr: the frame (time, level, topic) is never touched, and a
password with DEL, C1 or bidi characters is matched in its raw form. The forms a server
echoes a userinfo back in are replaced too: the `Basic` value and the decoded
`user:password` on stdout and stderr, the password alone (4 characters or more) on stderr
only, since it may well occur in the data. A userinfo without a password (`TOKEN@host`,
`TOKEN:@host`) is a token: the engine sends it as Basic `TOKEN:`, and the token takes the
password's place (the Basic value of `TOKEN:` and `TOKEN:` on both streams, the token alone
on stderr). Behind the exact strings, the userinfo of any other URL in stdout text is
replaced by pattern (`redactUrlUserinfo`, client `errors.ts`): one linear pass, each `://`
found with indexOf and the search going on right after it, so a URL glued onto the one before
it (`https://host://u:p@h`) is caught too; it runs over the whole printed answer, where a regex
tried at every word boundary took seconds for a 200 KB answer of `a.a.…`. `redactUrl` falls back to the same
text-based cut (`redactCredentials`, exported) for a value that doesn't parse as a URL.

### Methods

`packageSearch`, `packageShow`, `packageList`, `organizationList`, `organizationShow`,
`groupList`, `groupShow`, `tagList`, `resourceShow`, and the generic `action(name, params)`.

The typed methods take only the keys they document: `packageSearch` `q`, `fq`, `rows`,
`start`, `sort`, `facet_field`; `packageList` `limit`, `offset`; `organizationList` and
`groupList` those plus `all_fields`. CKAN ignores a parameter it doesn't know, so an
unknown or misspelled key (`qq`, `FQ`, a JSON `__proto__`) would run the call unfiltered;
it throws `GovDataValidationError` instead, naming the known keys. To send another CKAN
parameter, call `action("package_search", params)`, which takes any key. `fq` and
`facet_field` must be arrays of strings (a string used to be read character by
character), `all_fields` a boolean. `action()` checks values instead of keys: a string,
a finite number, a boolean or a valid `Date`, or a list of them; an object (which went
out as `[object Object]`), `NaN`, `Infinity`, a nested list, an empty list or a list with a
`null`/`undefined` entry throws `GovDataValidationError` (`queryValueProblem`). The query
builder drops `null` and `undefined`, so `{ q: [null] }` used to run the action with no `q`
at all, over the whole catalogue; `null` or `undefined` alone still mean "not given".

In the CLI, `--fq` and `--param` are repeatable; every other option that takes a value
(`--rows`, `--start`, `--sort`, `--limit`, `--offset`, `--query` and the global
options) is a usage error when given twice (`once` in `cli/shared.ts`), where commander
kept the last value.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/govdata-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/govdata-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/govdata-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers and fixtures (govdata.ts: a mock of the API)
apps/mcp/            # @maschinenlesbar.org/govdata-mcp — the MCP server, released with the CLI
packages/log/        # the log records (text/jsonl), shared by both apps
tools/image/         # the container images of both apps (build, push, smoke, SBOM)
tools/interop/       # the built MCP server against the official MCP client (own lockfile)
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag of every published app (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, own lockfile (release.yml's sbom job only)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so the MCP app shares it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { GovDataClient } from
  "@maschinenlesbar.org/govdata-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/govdata-client/internal/engine`) for what the
  CLI needs beyond that; `"./test/*"` reaches the client's test helpers from the CLI's
  tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** (and, the same, in `apps/mcp/package.json`).
  The root has none; a plain `npm version` at the root is refused. Release with
  `npm run bump -- <patch|minor|major>`, which bumps every published app together, commits (the
  bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    types.ts     # CkanEnvelope, PackageSearchResult + parameter objects
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, redirects, JSON decoding, error mapping
    errors.ts    # GovDataError / GovDataApiError / GovDataActionError / GovDataNetworkError / GovDataParseError / GovDataValidationError
    validate.ts  # the input rules (`…Problem` functions) and assertValid
    client.ts    # GovDataClient — CKAN actions over the engine (with result-unwrapping); actionRequest
    operations.ts # the skills' use cases: findDatasets / countDatasets / listFiles / getDataset /
                 #   listOrganizations
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver
    output.ts    # the JSON renderer: escaping, deep and huge answers
    commands/    # search / package / organizations / groups / tags / resource / action
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Design notes**

- **Input validation.** The library owns every input rule. The rules are pure `…Problem`
  functions in `validate.ts` (the reason a value is invalid, or `undefined`); the library
  enforces them with `assertValid` before any request and throws (a promise-returning method
  rejects with) `GovDataValidationError`, a `GovDataError`, with the message
  `Invalid <name>: <reason>`. The CLI's value parsers call the same functions, so the CLI and
  the library refuse the same inputs, and `run.ts` reports a `GovDataValidationError` as a
  usage error (exit 1, an `ERROR` record of `govdata.cli`).
- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`). The default
  uses `node:http`/`node:https`; tests inject a mock. This keeps the client free of any HTTP framework.
- The client unwraps CKAN's `{ help, success, result }` envelope and raises
  `GovDataActionError` (a `GovDataError` with `action` and CKAN's `__type` as `errorType`)
  when `success` is false, so callers work directly with `result`: CKAN can send its error
  envelope with HTTP 200, and the CLI logs it under `api` like the same error on an error
  status. A body that is not an
  envelope (`null`, an array, no boolean `success`) or has no `result` is a
  `GovDataParseError` (`GET <url>: unexpected response shape: expected …`), and
  the typed methods check the result's top-level shape (an object for `*_show`, an array for
  the lists, `count` + `results` for `package_search`); the generic `action` passes any result
  through. An answer that cannot be printed is an `OutputError` (`output.ts`; an ERROR record
  of `govdata.output`, exit 1) that names the cause: `The answer is nested too deeply to
  pretty-print.` (the stack) or `The answer is too large (more than 536870888 characters of
  JSON) to pretty-print.` (V8's longest string), with `; try --compact` only when the compact
  form of that very answer prints (probed with `compactPrints`, never assumed from the Node
  version). The printed JSON has DEL, the C1 controls and the bidi controls escaped
  (`escapeControlChars`; each becomes six characters, so it counts first: past V8's longest
  string it is `The answer is too large to print (N characters once its control characters
  are escaped).`, else it builds the text in 64 Ki chunks, never one `+=` per character,
  which died of a heap crash on 100 MB of DEL).
  `--compact` takes V8's fast path (`JSON.stringify(value)`, the only one that prints very
  deep nesting on Node 26) unless the answer holds a string or key of 64 Mi characters or
  more (`holdsHugeString`: iterative, linear, no allocation per value): on Node 26 the fast path aborts the process on a ~250 MB
  string from JSON.parse, so such an answer goes through the gap path (an empty gap, the
  same text).
- Library input is checked before any request, as the CLI checks its options (decision D8 of
  the 2026-10-21 fix plan: every value that goes into a request passes one rule for its kind,
  in `validate.ts`, which the CLI's `parseText`, `parseId`, `parseWith(sortProblem)` and
  `--param` use too):
  - **text** (`textProblem`; sent trimmed and in NFC, `normalizeText`): `q`, each `fq`, the
    tag query, every string `action()` parameter value. Refused: a blank value, a lone
    surrogate, a control character (but TAB/LF/CR), a format character (a zero-width space,
    a soft hyphen, a bidi control; ZWNJ/ZWJ are allowed);
  - **tokens** (`tokenProblem`; sent trimmed and in NFC, `normalizeToken`): the `*_show` ids
    (`idProblem`: also no `/`, not `.`/`..`), the sort (`sortProblem`: `<field> asc|desc[,
    …]`, so `metadata_modified sideways` is a usage error, not CKAN's HTTP 400), each facet
    field (`fieldProblem`: a Solr field name) and every `action()` parameter name (two names
    equal once trimmed, `q` and ` q`, are refused). Refused: a blank value and any control or
    format character;
  - **blank** (`isBlank`) is anything with nothing left once whitespace, control and format
    characters and combining marks are taken out: a lone zero-width space matches nothing;
  - **lists** are checked item by item (`listProblem`, `item 2 of 3: …`).
  A refusal quotes the value visibly (`quoteValue`: control, format and bidi characters
  escaped, `"el\u200bbe"`, cut at 500; decision D10), and commander's own echo of a rejected
  value is escaped the same way (`escapeTerminalText` in `run.ts`). An invalid action name or
  a paging value that is not a non-negative integer throws `GovDataValidationError` too
  (`Invalid <name>: …`; `undefined` and `null` mean "not given", for an `action()`
  parameter and for every parameter of a typed method: `packageSearch({ q: null })` and
  `tagList(null)` run without it, as `fq: null` always did), and the
  engine's numeric options must be integers in range (`timeoutMs` 0..2^31 − 1, `maxRetries`
  0..10, `retryDelayMs` 0..30000, `maxRedirects` 0..20, `maxResponseBytes` ≥ 0; `0` disables
  the timeout, retries, redirects or size cap). Every rejected input is a
  `GovDataValidationError`, whatever its type: a string or object where a number belongs, a
  non-string `baseUrl`, `userAgent` or action name, a non-function `transport` or `sleep` —
  never a raw `TypeError` and never the base `GovDataError`. Messages echo a rejected value
  by type, or quoted and cut at 500 characters.
- **Every value goes out canonical.** The search text (`q`, `govdata search [query]`), each
  Solr filter (`fq`, still sent as `fq_list`), the tag query and every string `action()`
  parameter value are sent trimmed and in composed Unicode, NFC (`normalizeText`, exported):
  a decomposed "Gewässer" pasted from a macOS file name, or a trailing space, matched
  nothing (live, `--fq "title:Gewässer"` found 112 datasets, the decomposed spelling 0:
  `title:` is an analysed field, not an exact code). Ids, the sort expression, facet fields
  and parameter names go out trimmed and in NFC too (`normalizeToken`): `package " haushalt "`
  exited 4 for an existing dataset. Inner whitespace is kept, and NFC changes no character
  of Solr's query syntax (all ASCII), so a `q` such as `title:Haushalt AND -type:x` keeps
  its meaning. NFKC is not used: it would rewrite characters (`ﬁ`, full-width forms) that a
  phrase or wildcard may mean literally. The CLI passes the values on as typed; the library
  canonicalises them.
- A generic `action(name, params)` exposes every read action even where there is no typed
  convenience method. The action name is validated against `^[a-z0-9_]+$` and URL-encoded, so
  it cannot inject extra path segments, query string, or fragments into the request URL.
- Redirects are followed up to `maxRedirects`; if a redirect crosses origin (scheme + host + port,
  so a same-host `https:` -> `http:` downgrade counts), only the engine's own `Accept` and
  `User-Agent` headers go along, so nothing else (e.g. a future auth/cookie header) leaks to
  another host or crosses the wire in cleartext.
- A base URL on plain `http:` to a host other than loopback (`localhost`, `127.0.0.0/8`, `::1`)
  gets one `WARN` record of `govdata.http` on stderr per run, before the first request (`action()` in
  `apps/cli/src/cli/shared.ts`). The sentence comes from the exported `cleartextProblem(baseUrl,
  secrets?)`: it names the host and, for a `user:password@`, "the base URL's credentials" (never
  the value). Help, version and usage errors never warn; stdout and the exit code are untouched.

### Library / technical terms

**API client.** [`GovDataClient`](packages/client/src/client.ts) — the typed wrapper over
the CKAN Action API, with result-unwrapping and a generic `action` escape hatch.
Usable as a library independently of the CLI.

**Request engine.** [`RequestEngine`](packages/client/src/engine.ts) — builds URLs,
serialises queries, applies retry/backoff, follows redirects, decodes JSON and
maps errors. Sits between the client's action methods and the transport.
`DEFAULT_BASE_URL` is `https://ckan.govdata.de`.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`http.ts`](packages/client/src/http.ts)). The default (`nodeHttpTransport`) uses Node's
built-in `http`/`https`; tests inject a mock. This is the only HTTP seam.

**Query builder.** [`query.ts`](packages/client/src/query.ts) — a dependency-free
query-string serialiser: omits `undefined`/`null`, repeats arrays as repeated
keys (`?fq_list=a&fq_list=b`), stringifies booleans/Dates, and encodes spaces as
`%20`. CKAN does not accept every parameter repeated: a repeated `fq` fails with
HTTP 409 and a lone `fq_list` is split into characters. A single `fq` is no way
out either: CKAN puts `+capacity:public` in front of it, and a top-level `OR` in
the filter then stops filtering. So `packageSearch` sends every filter as
`fq_list`, a single one twice (parentheses would break a negated filter: Solr
matches nothing for a nested `(-organization:x)`). Facet fields go out as the
JSON list `facet.field` expects.

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`io.ts`](apps/cli/src/cli/io.ts)): a client factory plus an I/O object (`out`/`err`).
Lets the whole CLI run in tests with a mocked client and captured output — no
subprocess.

**Error types.** [`errors.ts`](packages/client/src/errors.ts): `GovDataApiError`
(non-2xx, carries `status`/`detail`/`url`, with `isRetryable`),
`GovDataNetworkError` (transport failure/timeout, including the default transport's
per-hop scheme check), `GovDataParseError` (bad JSON, a number it cannot carry exactly, or an answer that is not a CKAN
envelope of the expected shape), `GovDataValidationError` (an input refused before any
request: a bad client option such as the base URL or User-Agent, or a bad method
parameter), and `GovDataActionError` (a `success: false` envelope on a 2xx status, with
`action` and CKAN's `__type` as `errorType`) — all extending `GovDataError`. Server text in a message (an error `detail`, a `success: false`
message, a redirect target, a parser's reason) is cut at 500 characters
(`MAX_MESSAGE_VALUE_LENGTH`, ending in "…"), never inside a surrogate pair (`cutText`), so a
message stays well-formed. It is cleaned first (`sanitizeServerText`): whole terminal escape
sequences, the remaining C0/C1 controls and DEL and every format character (Cf: bidi
controls, zero-width characters) are dropped and whitespace runs become one space, reading
at most the first 16 384 characters, so a hostile error message of millions of characters
costs neither time nor heap. Every other value an own message quotes from a server answer or
the user's input (an action name or parameter key, a scheme, a rejected string, a `--param`
value or key, an unknown command) is cut there too, so `err.message` stays bounded for a
library caller (a typed value after its userinfo is redacted, so a cut never leaves part of
a password); `GovDataApiError.body` keeps the full text.
A number JSON.parse cannot carry exactly (out of a double's range, `1e400`; past 2^53 in any
written form, `12345678901234567890`, `…890.0`, `9007199254740993e0`; non-zero but too small,
`1e-400`; a subnormal that does not print as written, `3e-324`, printed `5e-324`) is a
`GovDataParseError` `GET <url>: the number <N> cannot be represented exactly.`, never a changed value (`firstInexactNumber`, a linear scan
that skips strings; below 2^53 and above the smallest normal double, 2.2250738585072014e-308, a
decimal fraction keeps a double's precision). Past 2^53 the
number as printed (`String(value)`, the shortest decimal that reads back as the same double) is
compared with the number as written (`exactAtTheEdges`/`decimalOf`, no BigInt):
`12345678901234567890` prints as `12345678901234567000` and is refused, while `1E23` or
`1.7976931348623157E308`, a double a server printed in its own shortest form, prints as the same
number and passes. A member declared in `bigIntegerKeys` (decision D3 of the 2026-10-21 fix
plan) is exempt: its number is delivered as its exact literal, a JSON string, whatever its size,
so its type never depends on its value (`scanNumbers` quotes it in the same linear pass, before
`JSON.parse`; no reviver). The GovDataClient always declares Solr's `_version_`, which
`package_search` returns for `fl=_version_`: GovData sends it as a string already, and a mirror
that sends Solr's number (≈1.88e18) gets the same string instead of a refused answer.
Every error about an answer starts with the request, `GET <url>` (the URL that answered, after any
redirects, userinfo redacted, cut at 500; `RequestEngine.getAnswer` returns it with the value), so
a script's log tells which call failed: `GET <url>: the answer is not valid JSON (expected JSON,
got Content-Type "text/html").` (a proxy's maintenance page; the type is named when it isn't
JSON), `GET <url>: empty response body.`, `GET <url>: unsupported response charset "…".`,
`GET <url>: unexpected response shape: expected …`, and CKAN's error envelope
`GET <url>: CKAN action "<name>" failed: …` (`GovDataActionError.url`). Whatever an injected transport throws becomes a
`GovDataNetworkError` (`GET <url> failed: <reason>`, the original as `cause`); the
default transport's network errors read the same way, so they name the request. No
error and no client shows the base URL's password: the engine keeps the base URL in a
real `#private` field (so `console.log(client)`, `util.inspect` and `JSON.stringify`
don't reveal it), every URL in a message goes through `redactUrl`, and the base URL's
userinfo (raw and percent-decoded) and the forms a server echoes it back in (the `Basic`
value, the decoded `user:password`, the password alone from 4 characters, the user name
in its place when there is no password:
`echoedCredentialForms`; each also percent-encoded and as a JSON string spells it) are
scrubbed from error bodies and details, a CKAN `success: false` message and `__type`,
redirect targets, an answer's Content-Type and charset, transport error text and the `cause`
chain (`RequestEngine.scrub`). A detail is scrubbed again once decoded, since a JSON escape
(`\u00e4`, `\"`) hides an echo from the scrub of the body as sent; `GovDataApiError.body`
stays as sent unless its decoded text still holds an echo behind an escape, and then is the
decoded JSON written again with it replaced by `***` (`""` for a body too deeply nested to
write again). The CLI maps a `404` and CKAN's `Not Found Error` sent with HTTP 200
(`GovDataActionError.isNotFound`) to exit code `4`, other errors to `1`.

**Retry / backoff.** Transient `429` (rate limit) and `503` responses are
retried automatically, up to `maxRetries` (`--max-retries`, `0`–`10`, default
`2`). Each retry waits `retryDelayMs * attempt` (200 ms, 400 ms, …), or longer if the
response's `Retry-After` — delay-seconds or an IMF-fixdate, parsed strictly by
`parseRetryAfter` — asks for it, never shorter: `Retry-After: 0` or a date in the past
still waits the backoff, so retries never burst. A `Retry-After` above 30 s
(`MAX_RETRY_AFTER_MS`) is not retried: the error surfaces at once, and its message names
the requested wait ("the server asked to wait 120 s (Retry-After), longer than the 30 s
the client waits; retrying sooner won't help"). A reset connection
(`ECONNRESET`/`EPIPE`/`ECONNABORTED`, or undici's `UND_ERR_SOCKET`, anywhere in the
error's `cause` chain — `isTransientNetworkError`, exported) is retried with the linear
backoff too, whichever transport reported it. Only `GET` and `HEAD` are retried after a
reset; a timeout, a refused connection or a DNS failure is not retried.
Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`govdata.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `packages/client/test/engine.test.ts`, `apps/cli/test/retry-log.test.ts`.

**Transport contract.** The engine enforces its limits for every transport, not only
the built-in one: each call runs under the `timeoutMs` deadline (the request carries
an `AbortSignal` in `HttpRequest.signal`, aborted with the timeout error as its reason, which
the built-in transport honours, and the engine rejects at the deadline whether the transport
stops or not; the built-in transport stops with the signal's reason, and for a signal some other
caller aborted (the MCP server's tool call: its deadline, a cancellation) it says "Request
aborted by its caller before it finished", never a timeout it didn't have), and the body it
gets back is checked against `maxResponseBytes`. It accepts any `ArrayBuffer` view
(`Buffer`, a fetch `Uint8Array`, a `DataView`) or `ArrayBuffer` as the body, from any
realm, and reads headers (`Retry-After`, `Location`, `Content-Type`) from a plain object
in any case, a `Headers` object or a `Map` (read into a record without a prototype, so a
header named `__proto__` is an ordinary header). A malformed response (no numeric status, no
headers, a string body) and anything a transport throws become a `GovDataNetworkError`.

**Redirect credential-strip.** The one credential the client can send is the
userinfo of a base URL you set (`https://user:pw@mirror/`, for a mirror behind a
login). The engine never puts it into the URL a transport sees: it sends it as an
`Authorization: Basic` header per hop. Redirects are followed up to `maxRedirects`; a
redirect to the same origin, with a relative or an absolute `Location`, keeps the
header. If a redirect crosses origin — comparing the full origin (scheme + host +
port), so a same-host `https:` -> `http:` *downgrade* and an `http:` -> `https:`
upgrade count too — only the engine's own `Accept` and `User-Agent` are kept (an
allowlist, not a list of credential headers, which is never complete), so nothing
else leaks to another host or crosses the wire in cleartext; a `401`/`403` from the
target then says so ("the server redirected http→https, which dropped the base URL's
credentials; use an https base URL"). Userinfo in a `Location` is never used.
Transports are told `redirect: "manual"` (`HttpRequest.redirect`): the engine follows
redirects itself, and a response whose `HttpResponse.url` lies on another origin (a
fetch transport that followed one) is rejected as a `GovDataNetworkError`. A redirect
to a non-`http(s)` scheme (`file:`, `data:`, `javascript:`) is refused by the engine
with a `GovDataNetworkError` before any transport is called (the built-in transport
re-checks the scheme per hop as well). A redirect *is* still followed to
any origin, including private/link-local addresses; because this CLI is keyless
and only renders the response to the local user's terminal, that pivot yields an
attacker nothing, so no private-address block is imposed. Only 301/302/303/307/308
with a parseable `Location` are followed; any other 3xx (300, 304, 305, 306), a
missing or malformed `Location` and the redirect limit surface as a
`GovDataApiError` with a `location` field: `HTTP 302 for GET …: redirect to <target>
not followed`, plus `(stopped after 5 redirects)` at the limit. After a redirect, messages show
the URL a `Location` led to with the base URL's credentials scrubbed from it (in its path and
query too, as sent and percent-encoded), before it is resolved; so do an error's `url`, the
`onRetry` event's `url` and `getAnswer`'s `url`. A `Location` that doesn't parse is quoted
scrubbed.

**`maxResponseBytes`.** A hard cap on response body size (default 100 MiB; `0` =
unlimited) defending against memory exhaustion from a hostile/buggy endpoint. The
built-in transport aborts as soon as the body passes it; the engine checks the body any
transport returns. The message names the option and the CLI flag: `Response exceeded
the size limit of <n> bytes (maxResponseBytes; --max-response-bytes on the CLI)`. The
built-in transport joins small chunks as they arrive (at most 1024 kept unjoined, or 64 KiB),
so the memory an answer holds follows its bytes, not the number of chunks a server sends it
in: two million one-byte chunks used to exhaust a 256 MB heap.

**Charset.** A JSON body is decoded by the charset its `Content-Type` declares
(`TextDecoder`; UTF-8 when none is given), so a mirror or proxy that re-encodes to
Latin-1 still gives `Straße`, not `Stra�e`. A leading byte-order mark is dropped. An
unknown charset label is a `GovDataParseError` (`GET <url>: unsupported response charset "…".`).

Text in an answer is never changed silently (decision D2 of the 2026-10-21 fix plan): the
engine decodes with a `fatal` TextDecoder and, on bytes that are not valid in the charset,
decodes again with U+FFFD and counts what it replaced; a lone surrogate written as a JSON
escape (`\ud800` without its pair, which `jq` refuses, and the whole output with it) becomes
`\ufffd` too (`wellFormedEscapes`, one linear pass; the repaired text and `scanNumbers`' quoted
members are joined by a `TextBuilder` in batches, so millions of repairs fit a small heap). The answer is delivered, never refused
for one bad character, and the engine option `onWarning(message)` is told once per answer:
`GET <url>: 2 characters of the answer were not valid text (invalid bytes or a lone
surrogate) and replaced with U+FFFD.` A throw in it is swallowed. The CLI's `action()` logs
it as a `WARN` record of `govdata.api`.
A body too large to become one string (512 MB and more, possible only with
`maxResponseBytes: 0` or `--max-response-bytes 0`) is a `GovDataParseError`, `GET <url>: the
answer is too large to read as text (N bytes; the longest string is 536870888 characters).`,
not a plain `Error` ("Unexpected error" in the CLI); an error status with such a body keeps its
`GovDataApiError`, without the body.

**`RawResponse`.** The engine's raw-response shape (`data`/`contentType`/`status`/`url`, the
URL that answered)
— exported for completeness; action endpoints return decoded JSON.

**Global options.** CLI-wide flags resolved for every command and translated to
`EngineOptions`: `--base-url`, `--timeout`, `--user-agent`, `--max-retries`,
`--max-response-bytes`, `--compact`. May appear before or after the subcommand.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`, `types`),
everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation.
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`.
- **`engine.test.ts`** — URL building, JSON decoding, error mapping, 429/503 retry, redirects — mocked transport.
- **`client.test.ts`** — action URL/param mapping, result unwrapping, `success:false` handling — mocked transport.
- **`types.test.ts`** — the exported option types: a consumer compiled by `tsc` with `exactOptionalPropertyTypes` (starts a process, 30 s), and every option given as `undefined` means its default.
- **`parity.test.ts`** — CLI ↔ library parity: one input through `run()` and through the library on one mock transport (`parity()` in `apps/cli/test/helpers.ts`), same outcome on both sides.
- **`validate.test.ts`** — `assertValid`, the `…Problem` rules, and how `run.ts` reports a `GovDataValidationError`.
- **`cli.test.ts`** — end-to-end command parsing, `--param`/`--fq` handling and exit codes — mocked client.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`); the CLI-level checks are P23's.
- **`io.test.ts`** — `handleOutputErrors`: EPIPE on stdout exits 0, on stderr the run's code stands, any other stdout error is an ERROR record of `govdata.output`; stdout to a regular file gets every byte or an error (`stdoutWriter`).
- **`conformance-p*.test.ts`** — the checks shared across the `*-cli` repos (fix plan
  `.reviews/2026-10-05-exploratory/fix-plan.md` in the workspace), one file per pattern, the same
  code in every repo apart from an adapter block at the top: P1 credential redaction in CLI output,
  P2 in library objects and errors, P3 credentials across redirects, P4/P19 base-URL validation
  (P19 skipped: govdata reads no environment variable), P5 the transport contract (timeout, size
  cap, body types, header shapes, resets), P6 the retry floor, P7 pipes and exit codes (spawns the
  built bin), P8/P9/P13 charset, 2xx body shapes and error classes, P10 strict parameters and
  repeated flags; from the follow-up round 2026-10-06, P20 the stderr warning for a plain-`http:`
  base URL (environment and API-key cases skipped: no variable, no key), and P21 README links (a
  relative link must point at a file `files` ships, since npmjs.com shows the README; anything
  else is an absolute GitHub URL), and P23 the log on stderr (records with timestamp, level and
  topic; `--log-format text|jsonl`; since the 2026-10-09 fix plan also one line with
  nothing raw, well-formed and bounded, the secret replaced in the message only,
  commander's help one record per line, the format commander parsed, a malformed answer
  under `api`, echoed credentials replaced, an `a:b@c` value left alone; adapter switches
  `USAGE_EXIT` 1, `OUTPUT_OPTION` undefined: govdata has no `-o`); from the kit rollout
  2026-10-21, P24 the input corpus (fix plan 2026-10-21, D8 and D10: every text value, the
  search text, `--fq`, `tags --query` and an `action --param` value, is sent trimmed and in
  NFC or refused, never blank; every token, the action name, the four `*_show` ids and
  `--sort`, is sent trimmed or refused, never with a `/` or as a dot segment; a value of only
  invisible characters or combining marks is blank, and a refusal shows an invisible
  character escaped; adapter `USAGE_EXIT` 1, no list option) and P25 the response corpus (a number a double can't carry exactly, or an empty
  answer, is an error, never a changed value; via `--compact package`). P26 (`-o`
  integrity) is copied without its `-o` tests (govdata has no `-o`): stdout redirected to a
  file under `ulimit -f` exits 1 with an ERROR record of `govdata.output`, never 0. P27 (a big or odd answer is printed or
  refused in one clean record, within memory: 8 M numbers with `--compact` under a 256 MB
  heap, 20 MB of DEL escaped under 512 MB, 90 MB of DEL an ERROR of `govdata.output`; runs
  the built bin, 30 s; a lone surrogate or invalid bytes replaced with U+FFFD and one WARN; an
  answer in two million one-byte chunks read under a 256 MB heap). From the security audit
  2026-10-27: P28 hostile error answers (a number with a long run of zeros and a run of
  control-string introducers cost milliseconds; a 16 MB error message and 6 million lone
  surrogates end cleanly within a small heap; a credential echoed with JSON escapes, in a value
  the client quotes or in a redirect's Location never reaches an error; the adapter's error
  body is CKAN's error object, `quotedBody` its success:false envelope on HTTP 200, and
  `REDIRECT_ERROR` the redirect-limit message, since govdata follows redirects), P29 base-URL
  credentials (a userinfo without a password is a token, scrubbed in every form; a backslash in
  the base URL refused, and a scheme not followed by exactly `//` and the host, never echoing
  its password; requests go to the parsed host; the stdout redaction is linear, glued URLs
  included; `USAGE_EXIT` 1), P30 output links (copied with `HAS_OUTPUT_OPTION = false` and
  stand-ins for the `-o` kit's types: every test is skipped, govdata has no `-o`), P31 the
  release pipeline (the SBOM tool locked in `tools/sbom/`, installed without scripts, never
  through `npx`; pack, SBOM and release separate jobs, only the release job with `contents:
  write`, and it runs only `gh` on a tarball checked against the pack job's sha256; reads
  `release.yml` as text, no adapter). P27's and P28's bin runs start a process (30 s), as do
  `hostile-answers.test.ts` (a 16 MB CKAN error message on HTTP 500 and in success:false) and
  the client's `scanNumbers` memory test.

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; its `interop` job runs the MCP
  server against the official client.
- **images.yml** — build, smoke-test and scan both container images on every push and weekly
  (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs: `pack` (contents:
  read) verifies the tag matches `apps/cli/package.json`, writes the notes, tests, runs
  `npm pack --workspace apps/cli` and records the tarball's and the notes' sha256 as job
  outputs; `sbom` (contents: read) writes the two CycloneDX SBOMs (scoped to the `apps/cli`
  workspace) with the tool locked in `tools/sbom/` (`npm ci --ignore-scripts --prefix
  tools/sbom`, never `npx`); `release`, the only job with `contents: write`, checks the
  downloaded files against those digests and runs only `gh release create` with the four
  assets. To update the SBOM tool, change its version in `tools/sbom/package.json` and run
  `npm install --package-lock-only --ignore-scripts` there; don't chain its install into an
  npm script (the `tools/docs/` rule). The release also carries both image archives, their
  SBOMs, `SHA256SUMS` and signed provenance (see [Container image](#container-image)).
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): publishes the release's own files, both tarballs to npm via OIDC **Trusted
  Publishing** (no stored `NPM_TOKEN`) with provenance and both images to ghcr.io, each checked
  first against the immutable release and the provenance `release.yml` signed.
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/govdata-mcp`
(bin `govdata-mcp`), released in lockstep with the CLI: `npm run bump` bumps every published app
under `apps/` together, one version, one tag. Its npm README is the root `MCP.md` (prepack packs
`<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions, with their traps built in. The shared filters (`DatasetFilters`): an organization by slug or name, resolved against the catalogue's organizations (one facet request; several fitting are `ambiguous` with the candidates, none is `empty` saying where to look), the publishing body as a phrase in `extras_publisher_name`, a theme by code or German title (`THEMES`, `themeCode`), a file format in every spelling the datasets matching the other filters have (one format-facet request first, read whole: every raw value `formatOf` folds into the format, such as ArcGIS Hub's URI per portal, the IANA media type, the lower-case EU URI or a trailing space, the `MAX_FORMAT_SPELLINGS` most used, with a note on the rest; when datasets match the other filters but none has the format, an `empty` answer that says so and where the formats are listed, without the search; when none match at all, `formatFilter`'s usual spellings: the bare name, lower case, the EU file-type URI, `_SRVC` for services, free-text and MIME aliases), only datasets with files (`num_resources:[1 TO *]`), raw `fq`. `findDatasets`: a page of hits, each with its formats folded (`formatOf`) and the licences its files carry (`licenceOf`: a short name for the DCAT-AP.de, govdata.de and Creative Commons URIs, `2_0` read as `2.0`, every Creative Commons id of the DCAT-AP.de vocabulary named (`cc-by-nc-de/3.0` is CC BY-NC 3.0 DE), non-commercial and no-derivatives ones not open, an unknown one by its tail (with the name before a bare version); the dataset-level field only when no file names one); notes for metadata-only hits and repeated titles; paging (here and in `listFiles`) stops at `MAX_OFFSET` (100000): a page reads no result past it, so no `nextOffset` (its own or one a size-cap cut sets) points past what the input takes, and a note says when more match. `countDatasets`: rows 0; format and licence facets read whole (`facet.limit` -1) and folded into one value per format or licence (`upperBound` when several spellings were summed, `variants` the ten largest of them and `moreVariants` the number of the rest, so one value with a spelling per ArcGIS hub can't outgrow the result; values that name no format apart in `other`), the others read at limit + 1 so `complete` is known; all sorted by count (CKAN sends them unsorted). `listFiles`: the files of a page of datasets (every dataset scanned has its entry, in the page's order, `files` [] when it has none to list, so a size-cap cut of the page at its n-th entry goes on at offset + n), each link with its kind (`linkKind`: file, generated, service, page, api, template, broken, invalid for anything but an absolute http or https URL without control characters; a percent-encoded query read as one), format, extension where it differs, size, licence, attribution as plain text (tags stripped, character references decoded, and markup the publisher escaped stripped too; descriptions the same), `keyInLink`; services, links without a URL, other formats and repeated links counted in `skipped`; `counts`, `skipped` and the notes cover every dataset scanned (the notes say so), also those a size-cap cut leaves for the next page. `getDataset`: by name, id or page link (`datasetIdFrom`: `…/dataset/NAME`, `…/suche/daten/NAME`, the older `…/suche/-/details/NAME`); CKAN's `Not Found Error` (with HTTP 404 or 200) is `empty`, any other 404 (a proxy's page, a wrong base path) an error. `listOrganizations`: the organization facet in full. A search request over `MAX_REQUEST_LENGTH` (8000 characters under the Action API's base, percent-encoded) is refused before it is sent, a `GovDataValidationError` saying to shorten the query or the filters (GovData answers a much longer one with a redirect to its "not available" page). A query or filter Solr can't parse (CKAN's `Search Error`, HTTP 409) is a `GovDataValidationError` saying what to change, with Solr's reason from the error's body, not CKAN's dump of the Solr parameters. A facet asked for that is missing from the answer or not in CKAN's shape is a `GovDataParseError` naming the request. Every answer keeps the requests it made, as the client sends them (`requestsOf`; the client's `actionRequest` and `packageSearchQuery`, which `packageSearch` uses too). Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the five tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence (DL-DE Zero 2.0 metadata; each file's own licence; the link to DATA_LICENSE.md), the hints the server's messages give. A result's `source` is the requests it came from, several in braces (`{package_search?rows=0&facet.field=…,package_search?q=…}`). The CLI's other reads (the package, group and tag lists, a single resource, any action) answer no question the five don't. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`GovDataClient` as `Client`, `GovDataError` as `ClientError`, `GovDataNetworkError` as `NetworkError`, `apiBase`). `apiBase` is the base URL and the Action API's path (`…/api/3/action`). This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. GovData publishes no request limit, so the kit's limiter (2 at a time, 120 a minute) is the only pace. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop of this client, which follows redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../govdata-cli` (run in create-cli-template; `--check`
lists the drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped); `tools.test.ts` holds
this server's own (the five tools and the traps). The mock API is the client's `test/govdata.ts`
(`govdataApi`, `govdataAnswer`): it answers package_search and package_show from live answers
recorded on 2026-11-20, cut to the fields read (searches for Trinkwasserbrunnen and
Fahrradzählstellen with their link traps, Verkehr's and Radverkehr's facets, the catalogue's 60
organizations and 13 themes, the record of `trinkwasserbrunnen-wuppertal02be6`, CKAN's 404),
applying the filters the operations send. The stdio tests start the built bin (30 s each).
`tools/interop/` checks the built server against the official client 2.5.0 (stdio and HTTP; legacy,
auto and pinned 2026-07-28) in ci.yml's `interop` job; it has its own lockfile and is never
installed by the workspace, release or publish runs; the calls it makes and the mock's answers (one
per path) are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error (exit 1, the CLI's network exit code), one request to a mock upstream (`smoke.json`: `search Trinkwasserbrunnen --rows 2` against the recorded answer), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked;
on macOS port 5000 is often taken by the AirPlay receiver, hence 5055):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/govdata-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/govdata-cli@<index digest>
```

Without a registry (and without any pull), copy one platform out of the archive with the pinned
skopeo image into a docker archive (`skopeo copy --override-os linux --override-arch arm64
oci-archive:… docker-archive:…:govdata-cli:arm64`), `docker load` it and
smoke-test `govdata-cli:arm64`, as images.yml's arm64 job does.

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/govdata-cli` and `…/govdata-mcp`
(with the run's `GITHUB_TOKEN`), each checked first against the immutable release
(`gh release verify-asset`) and the provenance `release.yml` signed for that tag
(`gh attestation verify`). `apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins
these rules.

## Website

The project website — <https://maschinenlesbar.org/govdata-cli/> in English and
<https://maschinenlesbar.org/govdata-cli/de/> in German — is built from `site/` with
[Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components and
[Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI. Its originals are in `kit/` of the organisation
website's repository (`maschinenlesbar-org.github.io`): change them there and copy them into
every CLI with `node kit/sync.mjs`. `site/kit.json` holds the kit's version and the
checksums; the site build stops if a shared file was edited here. When the README intro
changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/govdata-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `govdata.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages and the help it shows
after one, unexpected errors), `api` (the API's
answers: an error status, CKAN's error envelope on HTTP 200, a `GovDataActionError`, and a
malformed answer, a `GovDataParseError`: bad JSON, not JSON, a number it cannot carry exactly, not a CKAN envelope, the wrong result shape, an
unknown charset; and a WARN for replaced text), `http` (the connection, the cleartext
warning) and `output` (a failed stdout write, an answer too deeply nested or too large to
print). Code logs through `logOf(deps)` and never writes diagnostics with `io.err`
directly. `run()` builds the logger from argv before commander parses it
(`logFormatFromArgv`, which skips the value of one of the program's own value options and takes the
first `--log-format`, used only for the records of a parse error; the program's `preAction`
hook then sets the format commander parsed, so `--user-agent --log-format=jsonl` logs
text), so commander's own usage errors are records too: its `error: …` an ERROR of `cli` (a `(Did you mean …?)`
line joined to it; the root action's own unknown-command error carries the same hint,
`suggestSimilar`), the help it shows after one an INFO record per line, and help shown as
an error without one (`govdata help <unknown>`) an ERROR "missing command: `govdata
<subcommand>`" before that help, so every failed run has an ERROR record
(`writeCommanderErr`). The log is built with the run's redaction (`withRedactedOutput`),
which replaces a secret (a password in `--base-url`) in the message only, before it is
escaped: the frame is never touched, and the secret is kept out of the log in either
format. `CliDeps.now` makes the timestamps testable. stdout
carries data only. What happens outside `run()`, in the bin shim, is logged too: a failed
stdout write is an ERROR record of `govdata.output` (`handleOutputErrors`, through
`processLogger(argv)`, in the format argv asks for, with the run's redaction). When stdout is
a regular file (`> out.json`), every byte is written (`stdoutWriter`, `writeAll`): Node's
stream wrote it with one `writeSync` and ignored a short count, so a file-size limit or a full
disk cut the output short with exit 0; now the failure (EFBIG, ENOSPC) is stdout's `error`,
an ERROR record and exit 1 (decision D6). So are
Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`): WARN records of
`govdata.cli`, through `installWarningLog`, which removes Node's default `warning` listener
and logs `(node) <name>: <message>` through `processLogger(argv)`. In `defaultDeps` a
record waits for stdout (`stderrAfterStdout`): it is held while stdout has a backlog and
written, in order, once it is gone, so with `2>&1 |` and a slow reader it never lands
inside the data. Conformance test P23 checks all of this, and its body is shared across the *-cli
repos.
