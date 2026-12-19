# Development

`openbar` is deliberately small: a one- or two-process OpenBSD status bar in
ISO C23.
This document describes the internal architecture and the invariants that
matter when changing it.

## Layout

```
openbar.h     shared ISO C23 declarations (struct conf, struct openbar,
              widget ids, IPC frame); includes only standard headers
config.c      configuration discovery + cwm-style parser (portable)
fmt.c         widget formatting + bar line composition (portable)
ipc.c         worker IPC codec + descriptor helpers (portable)
widgets.c     kernel metric collection: sysctl(2), getifaddrs(3), /dev/apm
net.c         network worker: HTTPS via libtls, worker sandbox, fork setup
openbar.c     display process: X11/Xft, event loop, refresh scheduling,
              worker supervision, display-process sandbox
compat/       embedded portability shims (<stdckdint.h>); on the include
              path before the system headers
tests/        host tests for the portable units and the locale policy
.github/      security policy, issue templates, Dependabot, and workflows
docs/         agent-knowledge validation contract and GitHub security notes
```

The portable units (`config.c`, `fmt.c`, `ipc.c`) use ISO C23 and POSIX
interfaces, plus the BSD `<err.h>` and `strtonum(3)` interfaces in `config.c`;
the test build supplies a `strtonum(3)` shim. They are what `make test`
compiles and runs.  The OpenBSD units must be verified against the real
OpenBSD and Xenocara headers on the target, but their logic is exercised
indirectly through the portable units' tests where possible.

## C23 usage

The project is built and maintained as ISO C23 (`-std=c23`) and uses the
following C23 features where they apply:

- native `bool`/`true`/`false` (no `<stdbool.h>`);
- `nullptr` for every null pointer constant;
- `static_assert` (including `alignof`/`sizeof` and IPC layout invariants);
- standard attributes `[[nodiscard]]` and `[[noreturn]]`;
- fixed underlying types on enums (`enum net_status : uint8_t`, and the
  internal enums pinned to `int`);
- `alignas`/`alignof` to state buffer alignment;
- `auto` for local declarations whose type is fixed by the initializer;
- `typeof`/`typeof_unqual` in the test harness macros;
- empty initializers (`= {}`) for zero-initialised locals;
- `<stdckdint.h>` (`ckd_add`/`ckd_sub`/`ckd_mul`) for size arithmetic;
- digit separators in numeric literals.

The header belongs to the C library, and OpenBSD's libc does not provide it
yet.  The clang and GCC resource headers that ship `<stdckdint.h>` are not a
replacement for it, so `compat/` holds an embedded shim: it is placed on the
include path (`-Icompat`), includes a real header with `include_next` when one
is reachable after `compat/`, and otherwise defines the three macros in terms
of the compiler's overflow-checked builtins (which is exactly what a standard
header expands to).  The checked-arithmetic API is therefore always present.

## Locale policy

`openbar` follows the OpenBSD base-system approach to locales: one interface
language (U.S. English), UTF-8 as the only text encoding, and no translation
machinery.  Concretely:

- `locale_init()` (fmt.c) pins `setlocale(LC_ALL, "C")` at startup and
  returns an error if the C locale is unavailable; `main()` refuses to run
  without it.  The C locale keeps libc formatting deterministic: `.`
  decimal point, no digit grouping, English libc diagnostics.
- `LANG`, `LANGUAGE`, `LC_ALL`, `LC_MESSAGES` and the other `LC_*`
  variables are never read; `setlocale(3)` is never called with the
  environment (`""`) or with a locale name, only with `"C"`.
- The date widget uses explicit English day/month abbreviation tables in
  fmt.c rather than `strftime(3)` locale data.
- The interface-name grammar in config.c uses explicit ASCII predicates
  instead of locale-sensitive `<ctype.h>` classification.
- Text is treated as UTF-8 end to end (Xft's `*Utf8` APIs); truncation of the
  bar line never splits a multibyte sequence (`bappend()` in fmt.c).  Input
  values are not validated as UTF-8.

The supported environment is `en_US.UTF-8` in the sense that openbar
behaves identically everywhere: the interface is English, all text is
treated as UTF-8, and no other locale's conventions (decimal commas,
translated names, legacy encodings) can ever affect it.

## State

`struct openbar` (in `openbar.h`) holds all mutable application state:

- `conf` – the parsed configuration (owns its strings);
- worker state – IPC descriptor, pid, receive staging buffer, deadlines;
- per-widget refresh deadlines (`due[]`, monotonic clock);
- collected metrics (hostname, CPU speed/temperature, memory, load,
  battery, addresses, VPN state);
- the composed bar line (`bar_text`), used for change detection, plus
  per-widget segments (`seg[]`) and the `dirty` flag. Drawing re-composes
  the line from the logo and segments.

There is no other mutable global state; the only file-scope variable is
`quit_flag`, a `volatile sig_atomic_t` in `openbar.c`, written exclusively
by an async-signal-safe handler and read in the main loop.

## Ownership and lifetime

The dynamic state is small and its ownership rules are explicit:

- `struct conf` owns every `char *` it exposes (`logo`, `interface`,
  `fontname`, `colors[]`).  `conf_defaults()` allocates the default `fontname`
  and all `colors[]`; `logo` and `interface` stay `nullptr` until a directive
  sets them.  It must be called on a zeroed or uninitialized structure; it does
  not free previous contents.  `conf_load()` replaces them (last directive
  wins) and always leaves the structure either fully valid or freed, and
  `conf_free()` releases them and is idempotent (it sets each pointer to
  `nullptr`).  No other object borrows these strings beyond the call in which
  they are used.
- The configuration path from `conf_resolve_path()` and the X authority path
  from `resolve_xauthority()` are owned by the caller; `main()` frees each
  exactly once, on every exit path.
- `struct openbar` is a stack object owned by `main()`.  All of its buffers
  are fixed-size inline arrays, so there are no owned strings; the only
  owned resources are the two descriptors (`ipc_fd`, `apm_fd`), closed on
  every exit path, including partial initialisation.
- The network worker is a forked child rather than an object with an owner:
  the parent holds `ipc_fd` and closes it to signal the worker, which owns
  `sv[0]` and exits on EOF.  No dynamic memory is shared across processes;
  the IPC frame is fixed-size, copied, and revalidated on receipt.
- `struct xstate` owns the X11 display, window, drawable, font and colours.
  `xstate_close()` is the single destructor and tolerates a partially
  initialised object, so it is safe to call from the error path of
  `xstate_open()`.

## Lifecycle

```
locale_init()           pin the C locale; fatal on failure
tzset(3)                cache zoneinfo before the unveil lock
parse arguments (getopt)
-> resolve configuration path ($HOME-aware, then defaults)
-> load configuration (fatal on malformed values)
-> fork network worker     only if "net" is enabled; the child unveils and
                           pledges itself ("stdio rpath inet dns")
-> XOpenDisplay, allocate Xft colours, open the font, create the window
-> open /dev/apm           only if "bat" is enabled
-> unveil(2) + lock        /tmp/.X11-unix, Xauthority, /dev/apm, font dirs
-> sample hw.cpuspeed      once; not pledge-readable later
-> pledge(2)               "stdio rpath" + vminfo + route as needed
-> event loop (poll(2))
-> cleanup
```

Fonts are opened **before** the unveil lock: fontconfig needs its
configuration and cache files during initialization.  Lazy fallback loading
for glyphs missing from the configured font may still open font files at
draw time, which is why the standard font directories remain visible and
`rpath` stays in the pledge set.

## Refresh model

Each enabled widget has a monotonic deadline (`due[]`) and a period.
The date widget derives its deadline from the monotonic clock but uses the
wall clock to align with the next minute boundary.

| widget   | period                 |
|----------|------------------------|
| date     | next wall-clock minute |
| cpu      | 5 s (temperature)      |
| mem      | 2 s                    |
| load     | 2 s                    |
| bat      | 30 s                   |
| vpn/net  | 10 s (interface state) |
| hostname | 60 s                   |
| public IP| 300 s, rate limited    |

The loop calls `poll(2)` over the X connection fd, the worker IPC fd and a
timeout computed from the nearest deadline (capped at one second).  When a
deadline passes, only that widget's collector runs; `compose_bar()` rebuilds
the bar line and sets `dirty` only when the text actually changed, so
redraws are skipped when nothing moved.  Expose events repaint from the
cached line without re-collecting metrics.

Collectors (`widgets.c`) and formatters (`fmt.c`) are separate: a collector
fills metrics, a formatter turns metrics into display text.  The renderer
(`draw_line` in `openbar.c`) only consumes the formatted segments and never
queries the kernel.

## Worker IPC

The protocol is described in `openbar.h`:

- request: one byte, `IPC_CMD_FETCH`;
- response: a fixed 65-byte frame (magic byte, v4/v6 status codes, two
  address strings), layout checked with `static_assert`.

Both peers run the same program image (`fork(2)`, no `exec`), so padding is
irrelevant, but the decoder (`ipc_decode`) still validates the magic byte,
the status codes, and each address whose status is `NET_OK` with
`inet_pton(3)` – the display process never trusts the worker blindly.

The parent uses a small state machine: `IPC_IDLE` → send request →
`IPC_FETCHING` → collect bytes with `recv(MSG_DONTWAIT)` until the frame is
complete.  A stalled worker (no complete frame within 30 s), EOF or a hard
error transitions to `IPC_BROKEN`: the descriptor is closed, the worker is
left to exit on EOF or a failed write, and public addresses show `N/A` until
restart.  There is no respawn: `fork(2)` after `pledge(2)` would require the
`proc` promise, which is deliberately not retained.  Reading is strictly
non-blocking, so a hung network never stalls the X11 event loop.

## Network worker

The worker is the only process with `inet` and `dns`.  Per fetch (IPv4 then
IPv6, sequentially):

1. `getaddrinfo("ifconfig.me", "443", ...)` – the numeric service avoids
   `/etc/services`;
2. non-blocking `connect(2)` bounded by `poll(2)` (5 s), one address from
   the resolved chain at a time;
3. `tls_connect_socket(3)` with SNI/hostname verification against
   `/etc/ssl/cert.pem`;
4. a bounded HTTP/1.1 `GET /ip` exchange with 5 s receive/send socket
   timeouts per operation; DNS and the whole fetch have no separate total
   deadline, so the parent's 30 s deadline can expire first;
5. response parsing: status line must be `200`, body must be exactly one
   address of the requested family, and the response buffer is 1024 bytes
   (1023 accumulated bytes already fails).

`libtls` and `libcrypto` are userland code; they need `rpath` in addition to
`stdio inet dns` because libtls opens `/etc/ssl/cert.pem` to verify the
server certificate (`dns` alone only covers the resolver files).

## Sandbox notes

- `hw.sensors` (CPU temperature), `gethostname(3)` and `getloadavg(3)` are
  permitted by pledge under any promise set.
- `hw.cpuspeed` is **not** pledge-readable under any promise set; the CPU
  frequency is sampled once before pledging.
- `APM_IOC_GETPOWER` is rejected under every promise set; when the battery
  widget is enabled and `/dev/apm` can be opened, the display process stays
  unpledged (unveil locked).
- The worker resets its inherited signal handlers before serving so the
  parent can terminate it normally.
- No external programs are executed; all metrics come from libc/kernel
  interfaces.

## Testing

```
make test
```

runs the compat self-tests and the four host test binaries (configuration
parsing, IPC codec, formatting, locale policy).  The test build uses
`-D_POSIX_C_SOURCE`/`-D_DEFAULT_SOURCE` and a `strtonum(3)` shim solely to
compile on non-OpenBSD hosts; neither appears in the production build.
`TEST_MAIN()` pins the C locale exactly like the production program, so the
results do not depend on the host environment.

`make test` also runs the locale matrix (`make test-locale`): the test
binaries are re-run under `LANG=en_US.UTF-8`, `LC_ALL=en_US.UTF-8`,
`LANG=de_DE.UTF-8`, `LANG=es_ES.UTF-8`, `LC_MESSAGES=fr_FR.UTF-8`,
`LANG=C`, `LC_ALL=POSIX`, legacy encodings (GBK, KOI8-R, ISO-8859-1) and
with no locale variables set.  Every run must exit zero, and stdout and
stderr must be byte-identical across all environments.  Suggested hygiene
before committing:

```sh
make test
clang -std=c23 -Icompat -Wall -Wextra -Wpedantic -Wconversion \
     -Wsign-conversion -Wshadow -Wformat=2 -Wundef -Wpointer-arith \
     -Wstrict-prototypes -Wmissing-prototypes -Werror -fsyntax-only \
     config.c fmt.c ipc.c
clang --analyze -std=c23 -Icompat -D_POSIX_C_SOURCE=200809L \
     -D_DEFAULT_SOURCE -include tests/strtonum.h config.c fmt.c ipc.c
```

On a non-OpenBSD host, add `-D_POSIX_C_SOURCE=200809L -D_DEFAULT_SOURCE` and
`-include tests/strtonum.h` when syntax-checking the portable units, matching
the test build. The OpenBSD units also need the Makefile's X11 include paths.

## GitHub security automation

Repository-side security configuration lives in `.github/SECURITY.md`,
`.github/ISSUE_TEMPLATE/config.yml`, `.github/dependabot.yml`,
`.github/workflows/dependency-review.yml`, and
`.github/workflows/scorecard.yml`. See `docs/github-security.md` for the
current remote settings, maintainer advisory runbook, and administrative `gh`
commands that must not be run automatically.

CodeQL default setup is managed in GitHub rather than by a workflow file; it
currently scans `actions` and `c-cpp` with build mode `none`. Do not add an
advanced `codeql.yml` while default setup is active. Dependabot covers only
`github-actions` because the project has no package manifests. Dependency
Review disables license checks and external Scorecard lookups because no
project license policy is defined. OpenSSF Scorecard runs only on the default
branch, uploads SARIF with its own category, and does not publish to external
services. The host tests remain local and are not run by these workflows.

Every external action is pinned to a full commit SHA; the approved pins are
listed in `AGENTS.md`. Workflows use explicit minimal permissions,
`cache-mode: none`, `persist-credentials: false`, timeouts, and concurrency
groups. Local YAML and workflow linting (`actionlint` and `yamllint`) validates
syntax but cannot prove remote feature settings or workflow success.

## Style

OpenBSD KNF (`style(9)`), tabs for indentation, 80 columns, BSD function
declarations, no comments that merely restate code.

## Agent and skill maintenance

Every repository change must include a substantive, relevant update to an
`AGENTS.md`, specialized agent definition, or `SKILL.md`. The root
`AGENTS.md` defines the required review, the nine-item Definition of Done, and
the final synchronization report. The six skills under `.agents/skills/` each
include their post-use maintenance procedure; `openbar-github-security` owns
GitHub workflow, policy, Dependabot, CodeQL, and advisory configuration. There
are no specialized agent definition files configured.

Run the structural checker after updating the applicable instruction files:

```sh
make check-agent-knowledge
```

For committed changes in a pull-request range, use
`make check-agent-knowledge BASE_REF=<target-branch-ref>`. The script
`scripts/validate-agent-knowledge.pl` uses Perl 5.14+ (JSON::PP core) and Git only. It
checks Git's changed paths, requires a substantive instruction diff, checks
skill frontmatter and required policy sections, and verifies relative Markdown
links. It checks structure rather than meaning; reviewers must still confirm
the instruction update captures relevant reusable knowledge. The
agent-knowledge validation workflow is manual-only and does not run on pull
requests; Dependency Review runs on pull requests, OpenSSF Scorecard runs on
pushes to `main`, branch protection rule changes, and a weekly schedule, and
CodeQL default setup runs remotely. The local Make target is complementary and
does not install hooks or alter branch protection.
