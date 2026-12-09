# Crypto generators

The constants and test vectors in `crypto/` are generated, not typed in.
These scripts reproduce them:

| Script | Writes |
|--------|--------|
| `gen_sha.py <crypto-dir>` | `sha256.sten`, `sha512.sten`: round and initial-hash constants computed exactly from the primes' cube and square roots |
| `gen_sha_tests.py <crypto-dir>` | `test_sha.sten`: expected digests from Python's `hashlib` |
| `gen_ed25519.py <crypto-dir> <this-dir> ed25519.sten.in` | `ed25519.sten`: the field constants (d, 2d, the base point, sqrt(-1)) and the group order, derived from the curve by `ref_ed25519.py` |
| `gen_ed_tests.py <crypto-dir> <this-dir>` | `test_ed25519.sten`: signatures from OpenSSL and Python's `cryptography`, plus invalid cases |
| `gen_sshsig_tests.py <out-file>` | `crypto/test_sshsig.sten`: signatures from `ssh-keygen -Y sign` (OpenSSH), plus invalid cases derived from them |

`ref_ed25519.py` is a Python model of the verifier with the same structure as
the Stenopos code; the test generator checks every case against it.

The generators no longer reproduce `sha*.sten` and `ed25519.sten` byte for
byte: those files have since gained `///` doc comments by hand, and
`sha256.sten` its block API (`sha256_init`/`sha256_block`/`sha256_finish`)
and a different layout for its constant table. Generate into a scratch
directory and compare the constants, rather than over `crypto/`:

```bash
cd tools/crypto
mkdir -p /tmp/gen
python3 gen_sha.py /tmp/gen
python3 gen_ed25519.py /tmp/gen . ed25519.sten.in
diff <(grep -o '0x[0-9a-f_]*' /tmp/gen/sha512.sten) <(grep -o '0x[0-9a-f_]*' ../../crypto/sha512.sten)
```

The test generators make new keys and signatures each run.
