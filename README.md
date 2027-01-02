# Stenopos Standard Library

The standard library for the [Stenopos programming language](https://stenopos.github.io),
written in Stenopos itself.

## Modules

| Module | Description | Status |
|--------|-------------|--------|
| `string` | Text utilities: split/join, trim, case, pad, search, char classes | **Implemented + tested** |
| `math` | abs/sign/min/max/clamp (generic), gcd/lcm, pow_int, floor/ceil/round, sqrt (Newton's method), isqrt (exact integer square root), pi/e/tau, popcount/floor_mod/mul_mod/power_mod, `Fraction` (exact rationals over int64) | **Implemented + tested** |
| `list` | Generic `List[T]` helpers: first/last, contains/index_of/count, copy/concat/fill/reverse/take/drop, permutations/combinations; extend/any/all/sum/truncate, also methods (`xs.extend(ys)`) after `import std.list` | **Implemented + tested** |
| `collections` | Typed List helpers: range, sum/min/max, count, concat, slice; `Deque[T]` (both ends in O(1)), `Counter`, `OrderedMap[V]` (str keys, insertion order) | **Implemented + tested** |
| `sort` | Sorting and searching | **Implemented + tested** |
| `heap` | A binary heap in a `List[T]` with your own order: `heap_push`, `heap_pop` (priority queues: Dijkstra, A*) | **Implemented + tested** |
| `algo` | `unique` (drop consecutive duplicates) for any element type | **Implemented + tested** |
| `io` | read_lines / write_lines / append_file over the file built-ins | **Implemented + tested** |
| `os` | Programs without a shell: `execute(argv)`, `execute_with(argv, ExecOptions)` -> `Output { code, stdout, stderr }`; `environ()`; signals: `watch_signals`, `wait_signal`, `SIGTERM`...; the shell when wanted (`run`); argv helpers. execute and signals need Syntagma rc.7 | **Implemented + tested** |
| `time` | Clocks (`unix`, `mono_ns`), `sleep_ms`, the UTC/local calendar, `format`/`rfc3339` (int64 seconds: exact past 2038). Needs Syntagma rc.7 | **Implemented + tested** |
| `convert` | Primitive ↔ string: int/int64/float/bool_to_str, parse_int32 / parse_int64 (null when not a number or out of range), is_int | **Implemented + tested** |
| `error` | Making Errors (ADR-0044 D2): `error(kind, message)`, `wrap(kind, message, cause)`, `retold`, `chain`. std throws NetError, TlsError, IoError, OsError and ParseError. Needs Syntagma rc.9 | **Implemented + tested** |
| `fmt` | Number and string formatting, radix conversion, `fixed` (a float rounded for display) | **Implemented + tested** |
| `bytes` | Byte buffers: building, little/big-endian reads and writes | **Implemented + tested** |
| `hex`, `base64` | Encoding and decoding byte buffers | **Implemented + tested** |
| `ipc` | Messages between programs over a stream socket (design ADR-0086): a `Channel` frames each message by its length (16 MiB at most, refused before it is read), is the `Transport` an interface's client takes (`CounterClient[Channel]`), and is what a server reads requests from; `dial`, `channel`, `receive`, `receive_within`, `send`. Needs Syntagma with interface declarations (after rc.10) | **Implemented + tested** |
| `ipc.l0` | How an interface's messages travel on L0, the OS nucleus (ADR-0086 §3.6): `to_l0` puts a message of at most 40 bytes in four register words (word 0 packs the header) and a longer one in the IPC buffer part (one page at most); `from_l0` rebuilds the bytes for the validator | **Implemented + tested** |
| `cap` | Capabilities on a hosted system (design ADR-0087): an open file descriptor as a `Cap[Fd]`, a `@unique` value that moves (into a function that keeps it, a list, out by `return`), can't be copied or made up outside this module, and is closed when its owner lets it go; `open_read`, `create`, `write`, `read`, `number`. `Caps` carries up to four with a message, and a `CapChannel` (a Unix socket; `listen_caps`, `connect_caps`) moves them to another process; `CapTransport` is what an interface's client takes when it passes capabilities; `Caps.lend` lends one for a call (the receiver gets its own descriptor, closed when the call is done). Needs Syntagma with `@unique` (after rc.10) | **Implemented + tested** |
| `l0` | The OS nucleus's capabilities for a program on L0 (ADR-0087): the kinds (`Memory`, `Frame`, `Endpoint`, `Thread`, `SchedContext`, `AddressSpace`), a `@unique` `Cap[K]` deleted when dropped, `derive` (attenuation), the retype calls and `call`, through `int $0x80`. Compiled with std; it runs once Stenopos programs run on L0 | Compiled |
| `json` | A JSON value tree, parser and serializer | **Implemented + tested** |
| `toml` | A TOML 1.0 reader for configuration (Tagma.toml, the registry index): a flat table of paths | **Implemented + tested** |
| `yaml` | A YAML reader for configuration: block and flow maps and lists, plain and quoted scalars, comments, YAML 1.2 types (`yes`/`on` are strings); anchors, tags, block scalars and multi-document files are refused with the line named. Look up by path: `get_str(doc, "scenes.dinner.actions[0].device")` | **Implemented + tested** |
| `hash` | Non-cryptographic hashes: FNV-1a, djb2, CRC-32, and MD5 (`md5`, `md5_hex`: broken for security, for checksums and old formats only) | **Implemented + tested** |
| `crypto.sha1`, `crypto.sha256`, `crypto.sha512` | SHA-1 (for HMAC-SHA1 in HOTP/TOTP only), SHA-256 and SHA-512 (FIPS 180-4) over byte buffers; `sha256_init`/`sha256_block`/`sha256_finish` for code that feeds blocks itself | **Implemented + tested** |
| `crypto.random` | A cryptographically secure random source (the OS's getrandom/getentropy): `random_bytes(n)` and `random_below(bound)` (rejection sampling, no modulo bias); failures throw | **Implemented + tested** |
| `crypto.ct` | Constant-time equality for secrets: `ct_eq` (byte buffers), `ct_eq_str` | **Implemented + tested** |
| `crypto.hmac` | HMAC (RFC 2104): `hmac_sha1`, `hmac_sha256`, `hmac_sha512`, constant-time `hmac_sha256_verify`/`hmac_sha512_verify`; RFC 4231 and RFC 2202 vectors | **Implemented + tested** |
| `crypto.hkdf` | HKDF-SHA256 (RFC 5869): `hkdf_sha256_extract`, `hkdf_sha256_expand`, `hkdf_sha256` | **Implemented + tested** |
| `crypto.otp` | One-time passwords: `hotp` (RFC 4226), `totp`, `totp_with` (SHA-1/256/512, RFC 6238), constant-time `totp_verify` with a drift window | **Implemented + tested** |
| `crypto.pbkdf2` | PBKDF2-HMAC-SHA256 (RFC 8018), two compressions per iteration | **Implemented + tested** |
| `crypto.scrypt` | scrypt (RFC 7914), the memory-hard password hash, with parameter limits (2 GiB at most) | **Implemented + tested** |
| `crypto.x25519` | X25519 Diffie-Hellman (RFC 7748): `x25519`, `x25519_base`, `x25519_shared` (refuses small-order points); constant-time ladder | **Implemented + tested** |
| `crypto.chacha20poly1305` | ChaCha20, Poly1305 and the AEAD (RFC 8439): `chacha20poly1305_seal`/`_open` (the tag is checked in constant time before anything is decrypted; a forgery throws) | **Implemented + tested** |
| `crypto.ed25519` | Ed25519 signature verification (RFC 8032; rejects non-canonical S) | **Implemented + tested** |
| `crypto.sshsig` | SSH signatures (`ssh-keygen -Y sign`) for ssh-ed25519 keys: namespace- and key-bound verification | **Implemented + tested** |
| `crypto.age` | File encryption in the age v1 format, interchangeable with the `age` tool (checked against age 1.1.1): `generate`, `parse_identity`/`parse_recipient` (`AGE-SECRET-KEY-1…`, `age1…`), `encrypt` to X25519 recipients, `encrypt_passphrase` (scrypt), `decrypt`, `decrypt_passphrase` with a bound on the work a file may ask for. Binary format only (no armor yet) | **Implemented + tested** |
| `random` | A seeded, deterministic pseudo-random number generator (not for secrets: see `crypto.random`) | **Implemented + tested** |
| `logging` | Leveled logging (TRACE..FATAL) to the console or a file, with component tags | **Implemented + tested** |
| `testing` | A tiny unit-test framework: expect / expect_eq / expect_true / expect_false / report | **Implemented + tested** |
| `assert` | Runtime assertions built on `fail`: assert / assert_eq / assert_ne / assert_false / unreachable | **Implemented + tested** |
| `fs` | Files and directories without a shell: `read` (text, null when missing), `read_bytes` (any file, as `bytes`), `write_atomic`, `list_dir`, `stat`, `exists`, `mkdir_all`, `rename`, `remove`, `remove_all`, `chmod`, `temp_dir`, `set_umask`; failures throw with the reason. Needs Syntagma rc.7 | **Implemented + tested** |
| `net` | TCP by name, IPv4 or IPv6: `connect`, `connect_timeout`, `listen`, `listen_on`, `accept`, `recv`, `recv_timeout`, `send` (what a connection carries is `bytes`), `poll`, `resolve`; failures throw with the reason. Needs Syntagma rc.7 | **Implemented + tested** |
| `http` | HTTP/1.1 server (keep-alive, chunked, strict framing; size limits and whole-head/whole-body deadlines) and client (`std.http.client`: http and https, response size limits; a body cut short of its Content-Length or last chunk throws; a request or response is text, and one that is not UTF-8 is refused) | **Implemented + tested** |
| `mqtt`, `mqtt.tls` | An MQTT 3.1.1 client: login, publish at QoS 0/1 (retained or not), subscribe and unsubscribe, `next(ms)` with keep-alive pings, reconnecting with backoff (subscriptions made again, unacknowledged messages resent); `std.mqtt.tls.connect_tls` for TLS (a program on TCP only links no OpenSSL). Broker input is bounded and checked | **Implemented + tested** |
| `tls` | TLS 1.2/1.3 client connections over OpenSSL 3: `connect`, `connect_timeout` with `verified()` (system CAs and host name) or `pinned(sha256)`, `send`, `recv`, `recv_timeout` (all `bytes`), `close`. Links OpenSSL into programs that import it | **Implemented + tested** |
| `kernel` | Linux kernel-module FFI bindings (printk, uaccess, chrdev, errno) | Designed |

Every implemented module has a sibling test program (`<mod>/test_<mod>.sten`)
that exercises each function and prints a PASS/FAIL summary.

## Running the tests

Each test is a standalone program; run it with the Stenopos compiler. The
tests import each other across modules (e.g. `os` uses `testing`), so point
`STENOPOS_STD` at this checkout so `import std.*` resolves:

```bash
export STENOPOS_STD=$(pwd)
stenopos run string/test_string.sten      # one module
for t in */test_*.sten; do                # all of them
    stenopos run "$t" || echo "FAILED: $t"
done
```

All of them print `PASS` on a green tree.

## A taste

<!-- given: int32 v = 150 -->
```stenopos
import std.string.{split, join, trim, to_upper}
import std.math.{sqrt, gcd, clamp}
import std.list.{contains, reverse}
import std.collections.{range, sum_i32}
import std.io.{read_lines}

// string
List[str] parts = split("a,b,c", ",")        // ["a", "b", "c"]
str joined = join(parts, " | ")              // "a | b | c"
str t = trim("  hi  ")                       // "hi"
str u = to_upper("stenopos")                 // "STENOPOS"

// math
float64 r = sqrt(2.0)                        // 1.41421...
int64 g = gcd(48, 36)                        // 12
int32 c = clamp(v, 0, 100)                   // generic min/max/clamp

// list (generic over the element type)
List[str] names = list_new()
names.push("stenopos")
bool has = contains(names, "stenopos")       // true, works for any List[T]
List[str] rev = reverse(names)               // new reversed list

// collections
List[int32] xs = range(1, 5)                 // [1, 2, 3, 4]: the end is excluded
int32 total = sum_i32(xs)                    // 10

// io (the calling function declares @cap(File))
List[str] lines = read_lines("data.txt")
```

## How std is loaded

Stenopos compiles **whole programs from source**: there is no binary library
format yet. std modules are compiled together with your program like any
other Stenopos source:

1. `import std.string` resolves against a std tree: the one `STENOPOS_STD`
   names, or else the tree installed with the toolchain (under the install
   prefix), so an installed compiler needs no configuration.
2. The compiler merges the imported std sources into your program's build,
   exactly as it merges your own modules.
3. Packages other than std come from the registry through tagma
   (`tagma dependency add <ns/name>`), also as source.

Design notes: functions are free functions (not methods) so they work with
Stenopos's current module system; names carry explicit type suffixes
(`sum_i32`, `abs_f64`) where generics can't yet express the constraint, and
generics (`min[T]`, `clamp[T]`) where they can. No FFI except in `kernel`
(the kernel's C ABI) and `tls` (OpenSSL): everything else, including `sqrt`,
is pure Stenopos over the language's built-ins. (`repeat`
turned out to be reserved by the compiler, hence `repeat_str`.)

## Writing a Linux kernel module

The `kernel` module wraps the C kernel ABI (it does not reimplement the
kernel). It is a design, not yet a working library: the bindings import
and type-check (`register_chrdev` is a `pub extern "C"`), but a module
needs a `static` struct (`FileOperations`), which the compiler doesn't
take yet, and the compiler can't yet build a `.ko`. The intended use:

```stenopos
import kernel.printk.{pr_info}
import kernel.uaccess.{copy_to_user_ok}
import kernel.chrdev.{FileOperations, register_chrdev}
import kernel.errno.{EFAULT}
import kernel.module.MODULE_OK

@section(".init.text")
pub func hello_init() -> int32 {
    pr_info("hello from a Stenopos module")
    return MODULE_OK
}

@section(".exit.text")
pub func hello_exit() -> void {
    pr_info("goodbye")
}
```

`examples/showcase/kernel_module.sten` sketches a complete character
device. Building a real `.ko` needs freestanding kernel-ABI codegen and
Kbuild (roadmap Phase 18) and struct statics; the bindings define the
intended surface today.

## Contributing

Each module lives in its own directory with a `mod.sten` entry point and a
`test_<mod>.sten` beside it. `check-style.sh` must pass (every source
formatted and lint-clean), and commits need a DCO sign-off (`git commit -s`).

## Documentation

Full API reference: [stenopos.github.io/language/reference/stdlib](https://stenopos.github.io/language/reference/stdlib/)
