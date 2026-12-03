# Trusted signing keys

## `openssh.dsc.gpg`

`pullsrc.sh` verifies the OpenPGP signature on the Debian source
`openssh_<version>.dsc` with `gpgv` against this keyring, and `compile.sh`
re-verifies it before extracting. Authenticating the `.dsc` authenticates
the whole OpenSSH source download: it carries the checksums of the
`.orig.tar.*` and `.debian.tar.*` files, which `dpkg-source -x` enforces.

- Key fingerprint: `374D 8CE4 DB96 E9CB D4C0 972A 606D 084E 4683 C079`
- UID: `Debian tag2upload service (key 1) <debian-tag2upload@lists.debian.org>`
- Obtained 2026-12-03 from `keyserver.ubuntu.com` over HTTPS; the same
  fingerprint was confirmed independently on `keys.openpgp.org`.
- Confirmed working against `openssh_10.6p2-1.dsc` (signature of
  2026-11-05): `gpgv` reports `Good signature`.

`gpgv` checks the signature cryptographically and does not fail on the
key's displayed expiry date — the signature above was made after that
date and still verifies — so expiry alone does not require a refresh.

## If verification fails

Both scripts abort with an error naming the `.dsc` when the signature is
bad or when the signer's key is not in this keyring. The latter happens
when Debian rotates the tag2upload service keys (they are numbered:
"key 1", "key 2", …) or when the pinned `OPENSSH_SIDPKG` was uploaded by
a different key. To refresh:

```bash
# 1. Fetch the missing key (take the key ID from the gpgv error message):
wget -qO- 'https://keyserver.ubuntu.com/pks/lookup?op=get&options=mr&search=0x<KEYID>' \
  | gpg --dearmor > /tmp/newkey.gpg

# 2. Merge it with the existing keys into a fresh keyring:
GNUPGHOME=$(mktemp -d)
gpg --homedir "$GNUPGHOME" --import keys/openssh.dsc.gpg /tmp/newkey.gpg
gpg --homedir "$GNUPGHOME" --export > keys/openssh.dsc.gpg.new
mv keys/openssh.dsc.gpg.new keys/openssh.dsc.gpg
rm -rf "$GNUPGHOME"

# 3. Check the result, update the fingerprint list above, and commit:
gpg --no-default-keyring --keyring keys/openssh.dsc.gpg --list-keys --with-fingerprint
```
