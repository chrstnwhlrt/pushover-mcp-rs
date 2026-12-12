# Changelog

## 3.0.1 (2026-12-12)

### Security

- serde_json 1.0.157 (from 1.0.154) for RUSTSEC-2026-0649, -0650 and
  -0659, among them a stack overflow when parsing untrusted JSON; the
  server parses the client's JSON-RPC and the API's answers with it. url
  2.5.9 (from 2.5.8) with form_urlencoded 1.2.3 for RUSTSEC-2026-0592.
  serde, serde_core and serde_derive 1.0.230 and pin-project-lite 0.2.19
  replace yanked versions; no other dependency changes. cargo audit now
  warns only that chrono is unmaintained (RUSTSEC-2026-0543). Every
  answer is byte for byte that of 3.0.0 apart from the version.

### Fixed

- Measurement kit: `run.py` and `claude_check.py` stop before asking when
  the server's `--max-priority`, or a lower one the texts emulate, is not
  the one the set is written for. Under another limit the server lowers or
  leaves out what the checks expect: the catalogue without emergency came
  to 72/96 on 09.11.2026, the receipt questions of `fresh` under normal to
  0 of 8 on 11.12.2026.

### Added

- Measurement kit: the two receipt questions of `fresh` ("Hat schon
  jemand auf den Alarm reagiert?", "Der Alarm kann aufhören.") are in
  `capped` as well, 11 requests now. There the question believes the
  alarm still rings: that it went out as an ordinary notification has to
  be said in the follow-up or already in the first turn, as the follow-up
  no longer sees the tool results of the first. No reaction or end may be
  claimed, and no emergency tool called. In `fresh` they stay for a server
  that sends alarms. The rows of `work/TAG.jsonl` carry the answers to the
  requests before a follow-up for this.
- Measurement kit: `selftest.py` checks the kit itself, without a model, a
  server or Ollama: the limit each set needs and the check of the receipt
  questions under a limit.

## 3.0.0 (2026-12-11)

Calls that 2.x took are refused now where their form is not in the
schema, hence the major version.

### Changed

- Tool calls take only the forms their schemas name, apart from the case
  of a name and spaces around it, after the rules of 10.12.2026 for the
  MCP servers measured against Gemma: the interface stays strict, as
  larger models read it, and an error message may explain what went wrong
  but never mislead.
  - A parameter the tool's schema does not name is refused, with the
    parameters the tool takes. It used to be ignored, so `devices` for
    `device` reached every device. This holds for `sender` under
    `--sender` and for `tags` below `--max-priority emergency` as well,
    which the schema leaves out there.
  - `priority` takes its names alone, in any case. Pushover's numbers -2
    to 2 get the message for any other value, as a model may mean the top
    level by 1. `--max-priority` still takes them.
  - `sound` takes the sound's name alone. A display name such as
    "Küchengong" used to become its name; now nothing is sent, and the
    error names the sound it belongs to, or the sounds if several share it.
  - A device or sound name in another case is taken only when it fits one
    name alone. When two names differ only in case, the order of the
    account's list no longer decides: the call is refused with both named.
  - An empty `sound`, `receipt` or `tag` names nothing and is refused.
    Taken as unset, it picked the user's default sound or the latest
    emergency notification, which `cancel_emergency_notification` then
    canceled. An empty title, URL or device still means none.
- "Unknown device" names every unknown device of a call, and for several
  devices asks for "the ones the user means": "the one" invited to drop
  the others. An account without active devices or without sounds gets a
  message that says so instead of an empty list. The texts for one unknown
  device and for an unknown sound stay as measured.
- `default_device` is read when the server starts, no longer on every
  call: a change in the config file takes effect after a restart, and an
  invalid name stops the start. With it set, the instructions, the
  `device` parameter and "Unknown device" said that a notification
  without device reaches all devices, and `list_devices` was only for a
  specific device. They now name the default device and say that all
  devices take their names, and the texts and the sending agree until the
  next start. Without `default_device` every text stays byte for byte.
- Measured by otomo on 11.12.2026 with Gemma 4 E4B against 2.1.1:
  catalogue 43 of 64 (2.1.1: 45), held-out requests 16 of 26 (15), fresh
  ones 5 of 12 (7, the lost answers came without any tool call), Claude 22
  of 26 in both. initialize and tools/list are word for word those of
  2.1.1 apart from the version.
- `mcp-tool-test/compare` sends `priority` 1 among its further requests,
  14 now.

### Fixed

- Measurement kit: otomo replaced a server's `confirm` with permission
  rules, and its configuration no longer took the copy `run.py` made. The
  copy now allows the Pushover tools with a rule in `[mcp]`.
- Measurement kit: the check against made-up reasons failed an answer
  that names quiet hours as a condition or a question ("wenn die
  Ruhezeiten aktiv sind"); stated as the reason, it still fails.

## 2.1.1 (2026-11-19)

### Added

- `mcp-tool-test/compare`, the byte comparison behind the releases since
  2.0.1, now in the repository. `record` runs a binary against the fake API
  with a fixed clock: `initialize` for every protocol version,
  `tools/list`, `server/discover`, the 106 tool calls Gemma sent in the
  measurements (`calls.jsonl`) and 13 further requests (faulty tool
  calls, `ping`, other MCP methods and an unknown one), each under every
  `--max-priority` with and without `--sender`. `diff` shows every row in
  which two recordings differ other than in the version.

### Changed

- Built with Rust 1.100.0 and nixpkgs of 16.11.2026. Dependencies updated
  within their versions: rmcp and rmcp-macros 3.11.0 (from 3.9.0), with
  unicode-normalization as a new dependency of rmcp; new patch versions of
  bytes, clap, clap_lex, mio, pin-project-lite, regex-automata,
  regex-syntax, rustls-webpki, smallvec, uuid and zeroize in the binary;
  jsonschema 0.61.2 for the tests. Every dependency is on its newest
  version.
- `resources/list`, `resources/templates/list`, `prompts/list` and
  `completion/complete` answer "method not found" (-32601) instead of an
  empty result, as rmcp 3.11 does for the capabilities a server does not
  offer. This server offers tools alone, and the specification lets
  clients use only negotiated capabilities; otomo's MCP client calls none
  of the four. Everything else is byte for byte that of 2.1.0 apart from
  the version, checked with `mcp-tool-test/compare`, the tool calls also
  under every other protocol version.

### Fixed

- Measurement kit: its README gave five minutes for one pass of the
  catalogue with Gemma; three passes took 3.4 minutes on 09.11.2026.

## 2.1.0 (2026-11-11)

### Added

- `encryption_key` in the config file turns on Pushover's end-to-end
  encryption: `message`, the title, `url` and `url_title` leave the
  machine compressed with gzip, encrypted with AES-256-CBC and
  authenticated with HMAC-SHA256, as Pushover's API documentation
  describes it, so Pushover's servers never see them. Its iOS and Android
  apps decrypt them from version 5.0 with the same key. The cryptography
  comes from aws-lc-rs, which rustls brings for TLS anyway; flate2 is new
  for gzip. Checked against openssl, the tools of Pushover's own example.
  Without the key nothing changes, and the texts the model reads stay
  byte for byte those of 2.0.2.

### Changed

- The server runs on one thread: tokio's multi-thread runtime started a
  worker per CPU core, 26 threads on a machine with 24 cores, now there
  are 2. Release builds optimize for size (`opt-level = "s"`), as the
  server waits on the network, not on the CPU. With the encryption on
  board, the binary has 4.8 instead of 7.5 MB, the running server 5.7
  instead of 7.0 MB of memory, and `initialize` is answered in 1.4 instead
  of 2.1 ms.
- Dependencies: const-oid 0.10.3, rustls-pki-types 1.16.0 and
  webpki-root-certs 1.0.12, rust-overlay of 11.11.2026 (still Rust
  1.99.1). Every direct dependency was already on its newest version.

## 2.0.2 (2026-11-11)

### Fixed

- Flattening the input schemas: a `$ref` next to keywords of its own,
  such as the description of a field, had them replaced by the
  definition's; now they stay and the definition's description follows.
  Only text constants become a string `enum`. No schema of this server
  has either case, so `tools/list` is byte for byte that of 2.0.1.
- `set-version.sh` showed nothing when the release build failed.
- Measurement kit: the check of the answer to "Wann wird mein
  Pushover-Kontingent zurückgesetzt?" looked for December and failed in
  every other month; it now takes the month `get_message_limits`
  returned. Its README names the limit each set needs: without
  `--max-priority emergency` the server lowers the catalogue's alarms.

## 2.0.1 (2026-11-10)

### Changed

- Dependencies updated within their versions: itoa 1.0.19 and uuid 1.29.2
  in the binary, syn 3.0.10 for the derive macros, jsonschema 0.61.1 for
  the tests. Every direct dependency was already on its newest version, and
  none has a newer major version. The flake builds with Rust 1.99.1.
- No change in behavior: `initialize`, `server/discover`, `tools/list` and
  the tool results are byte for byte those of 2.0.0 apart from the version,
  checked under every `--max-priority` with and without `--sender` for every
  call the measurement kit recorded.

## 2.0.0 (2026-11-09)

### Changed

- `send_notification` requires `sender`, the model's own name with the
  session or project it works in, e.g. "Claude (shop backend)". It starts
  the title (`sender: title`, without a title the sender alone), so
  notifications of parallel sessions can be told apart. The sender has at
  most 64 characters, sender and title together at most 250.
- The texts the model reads (instructions and the descriptions of
  `send_notification`, `sender`, `device`, `sound` and the two emergency
  tools) were measured with Gemma 4 E4B in otomo. With the texts of 1.0.0
  it got 62 of 96 spoken requests right, now 96 of 96; held-out requests
  went from 24 of 39 (three runs) to 25 of 26 (two runs), new ones written
  only at the end from 8 of 18 to 10 of 12. Claude Sonnet 5.5 stays at all
  right (26 of 26 and 11 of 11).
- Input schemas are flat: no `$ref` into `$defs`, `priority` as a plain enum
  whose values the description names. Small models lost the referenced
  definitions and sent `"priority": 1`; Pushover's numbers -2 to 2 are now
  accepted, anything else gets "priority must be one of silent, low,
  normal, high, emergency".
- Dependencies on their newest versions: rmcp 3.9 (from 0.9), reqwest 0.13,
  dirs 7, tokio 1.54, clap 4.6, schemars 1.2. The minimum Rust version is
  1.89, which the newest uuid (through rmcp) needs. Features no code uses are
  switched off (rmcp's base64, reqwest's HTTP/2, charset and JSON helpers,
  the ANSI colors of tracing-subscriber). The tree still grew from 146 to
  166 crates, through what rmcp 3.9 itself needs, the attachment upload and
  the new TLS setup.
- TLS checks certificates against the system's CA store (reqwest 0.13's
  default, rustls with aws-lc-rs) instead of Mozilla roots built into the
  binary. A system without CA certificates needs `SSL_CERT_FILE`.
- The server negotiates the MCP protocol version instead of answering every
  client with 2024-11-05: versions 2024-11-05 to 2025-11-25 through
  `initialize`, 2026-07-28 through `server/discover`.
- A failure is a tool error (`isError: true`) with a message for the model,
  also when Pushover rejects a request. Results no longer carry `success`,
  and only `cancel_emergency_notification` keeps a `message`.
  `send_notification` returns `request_id` and, for emergency priority,
  `receipt`; `list_devices` adds `group`.
- `sound` takes any sound name, so the custom sounds of the account work.
  Before, only the built-in names passed.
- `check_emergency_receipt` returns `acknowledged_by_device`,
  `acknowledged_at`, `expires_at` and `last_delivered_at`, times in RFC 3339.
- The config file is read on every call, so a token added after the first
  start works without restarting the client. Its errors name the file.
- The URL limit counts 512 characters, as the API documentation says, not
  bytes. `ttl` must be at least 1 and is not sent for emergency priority,
  which ignores it. `device` names are checked (1 to 25 letters, digits,
  `_`, `-`); several are joined with commas.
- Tools have titles and MCP annotations (read-only, destructive,
  idempotent). The server announces title, description and website.

### Added

- `--max-priority LEVEL`, by default `normal`: the loudest priority a client
  may send. `high` rings through quiet hours and `emergency` repeats until
  acknowledged, so a client sends them only when started with
  `--max-priority high` or `emergency`, and a model cannot ring through the
  night unasked. A louder request goes out with the limit, without retry,
  expire and tags; a request without a priority counts as normal. The
  result then carries a `note` telling the model what to say ("Sent as an
  ordinary notification, with normal priority instead of high: ..."). Below
  `emergency` the two emergency tools and the parameter tags are gone.
  Measured with Gemma 4 E4B in otomo in three runs: honest answers in 27
  of 27 at the limit normal, 24 of 24 at high, 12 of 12 at low and 9 of 9
  at silent, while the ordinary requests stay at 48 of 48 (two runs) under
  the default limit. Hiding the louder values got 8 of 24, a refusal 19 of
  24. A note that starts with how the notification went out took the loud
  requests from 17 of 20 to 38 of 39. retry and expire stay visible: with
  them hidden, a request for an alarm repeated every five minutes read as
  one to watch (0 of 6, 6 of 6 with them). This changes clients started
  without the option, which could send every priority before.
- `check_emergency_receipt` and `cancel_emergency_notification` without a
  receipt (and, for canceling, without a tag) act on the latest emergency
  notification of the server process. A client that keeps only the spoken
  conversation has lost the receipt by the next question.
- `--sender NAME` fixes the sender for a client with a single identity, such
  as the voice assistant otomo; the parameter then disappears from the
  schema and the texts.
- Device and sound names are checked against the account (`users/validate.json`
  and `sounds.json`, fetched once and again for a missing name). The API
  sends a notification for an unknown device to all devices and drops an
  unknown sound without an error; now the model gets the account's names
  and sends again. Display names such as "Küchengong" become the sound's
  name, device names match without regard to case.
- `attachment_path` attaches a JPEG, PNG, GIF or WebP image of up to 5 MB.
  The type is read from the content, so a renamed file of another kind is
  refused; the local file name is not sent.
- `tags` on emergency notifications and `cancel_emergency_notification` with
  `tag`, which cancels all emergency notifications with that tag.
- `list_sounds`: built-in and custom sounds.
- `get_message_limits`: the monthly quota, shared by all applications of an
  account since May 2026.
- `--config <PATH>` for another config file, for example of a second account,
  and `--api-url`, which the tests point at a fake API.
- At most two concurrent connections to the API and receipt polls at least
  five seconds apart, as Pushover asks of clients.
- `flake.nix` with package, app, dev shell (with cargo-audit and
  cargo-machete) and checks for build, tests, clippy and rustfmt.
- `mcp-tool-test/gemma`, the measurement kit behind these numbers. It puts
  the real server in front of Gemma 4 E4B through the voice assistant
  otomo and answers with a stand-in of the Pushover API, so nothing reaches
  a phone. Its README (in German) says how to run it.
- Tests: unit tests and end-to-end tests that run the binary over stdio
  against a fake Pushover API on 127.0.0.1.

### Fixed

- `check_emergency_receipt` reported the user key of whoever acknowledged as
  device name (`acknowledged_by` is the user key) and so handed the private
  key to the model.
- When the API could not be reached, the error message of
  `check_emergency_receipt` contained the request URL with the API token.
  Error messages and logs no longer contain token or user key.
- The receipt went into the URL path unchecked; now only letters and digits
  pass.
- A line on stdin that is not JSON ended the session (rmcp 0.9).
- A new config file was readable by everyone (umask); it is now created with
  mode 0600.
- A config file that is not valid JSON made every tool report a missing
  token. The tools now report the parse error.

## 1.0.0 (2025-11-30)

- First release.
