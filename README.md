# FreeRDP with RD Gateway HTTP Extended Auth SC (smart card)

This is a fork of [FreeRDP](https://github.com/FreeRDP/FreeRDP) that adds support for the
RD Gateway **HTTP Extended Auth SC** authentication method
(`HTTP_EXTENDED_AUTH_SC = 0x01`), used by RD Gateway deployments that require smart card
logon.

The original upstream README is kept in [README.upstream.md](README.upstream.md).

## What is added

The smart card extended authentication is implemented in
`libfreerdp/core/gateway/rdg.c`:

1. The RDG handshake requests `HTTP_EXTENDED_AUTH_SC` and the HTTP request carries the
   `RDG-Auth-Scheme: SMARTCARD` header; the transport is the RDG WebSocket
   (`/remoteDesktopGateway/`, `101 Switching Protocols`).
2. Inside the WebSocket, client and gateway exchange `PKT_TYPE_EXTENDED_AUTH_MSG`
   packets (`errorCode u32`, `tokenLen u16`, token) whose token is a TLS record:
   - client `ClientHello`;
   - gateway `ServerHello`, `Certificate`, `ServerKeyExchange`,
     `CertificateRequest`, `ServerHelloDone`;
   - client `Certificate` (smart card certificate and chain), `ClientKeyExchange`,
     `CertificateVerify` (signed by the card), `Finished`.
3. After the TLS handshake the client sends a NUL-terminated UTF-16LE binding token
   `"{RDG-Connection-Id}:{container GUID}"` and waits for the gateway's empty
   extended-auth packet (authentication acknowledged).
4. The regular RDG tunnel creation (`TUNNEL_CREATE`, `TUNNEL_AUTH`,
   `CHANNEL_CREATE`) then follows.

The client certificate and private key are loaded from PKCS#11 through the OpenSSL 3
`pkcs11` provider (`OSSL_STORE`, module given by `PKCS11_PROVIDER_MODULE`), so any
PKCS#11 module and certificate can be used. The certificate chain sent to the gateway is
built from every certificate the token exposes.

## Other fork changes

Besides the RDG smart card authentication, the fork carries two fixes needed to use it
with a JaCarta token:

- `winpr/libwinpr/ncrypt/ncrypt_pkcs11.c` — load the PKCS#11 module with
  `RTLD_DEEPBIND|RTLD_NODELETE` so it binds its own libpcsclite and stays loaded for
  MIT krb5 PKINIT; enumerate `CKO_CERTIFICATE` objects when the token exposes no
  `CKO_PUBLIC_KEY` entries; tolerate `CKR_CRYPTOKI_ALREADY_INITIALIZED` and only
  finalize modules we initialized ourselves.
- `libfreerdp/core/smartcardlogon.c` — print the slot id as 32 bits in the PKINIT
  arguments (JaCarta uses slot `0x1ffff`, which `PRIu16` truncated).

Based on upstream `master` at `81515ba76`; the changes were developed and tested
against FreeRDP `3.33.1` as well.

## Building

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DCMAKE_INSTALL_PREFIX="$HOME/.local/opt/freerdp-rdg-smartcard" \
  -DWITH_SERVER=OFF -DWITH_WAYLAND=OFF -DWITH_FFMPEG=OFF -DWITH_CUPS=OFF \
  -DWITH_FUSE=OFF -DWITH_SYSTEMD=OFF -DWITH_AAD=OFF -DWITH_JSON_DISABLED=ON \
  -DWITH_PKCS11=ON -DWITH_SMARTCARD_PCSC=ON -DWITH_KRB5=ON
cmake --build build -j"$(nproc)"
cmake --install build
```

Required: OpenSSL 3 with the `pkcs11` provider, p11-kit, pcsc-lite/pcscd and MIT krb5
with the `krb5-pkinit` plugin.

## Enabling the feature (prototype)

The prototype is controlled by environment variables (to be turned into FreeRDP
settings/CLI options):

| Variable | Meaning |
| --- | --- |
| `FREERDP_RDG_SC=1` | enable `HTTP_EXTENDED_AUTH_SC` |
| `FREERDP_RDG_SC_MODULE` | PKCS#11 module used for the inner TLS handshake; defaults to `JACARTA_PKCS11` if that is set |
| `FREERDP_RDG_SC_URI` | PKCS#11 URI of the client certificate (`...;type=cert`) |
| `FREERDP_RDG_SC_GUID` | key container GUID used in the binding token; required for a real gateway (see the limitations below) |
| `FREERDP_RDG_SC_PIN` | smart card PIN (otherwise asked via `systemd-ask-password`, falling back to a prompt on `/dev/tty`) |

For the connection to the target, the regular `/smartcard-logon` PKINIT options can be
used together with a krb5 configuration that points to the RD Gateway KDC proxy.

## Known limitations / TODO

- The binding token requires the smart card key container GUID; it is not derivable
  from PKCS#11 yet. If `FREERDP_RDG_SC_GUID` is unset a random GUID is sent, which a
  real gateway rejects (`0x80070005`) — that fallback is only useful for lab/mock
  setups. Extract the value once on a Windows client (`certutil -store -user My` →
  `Container:`) and pass it for production use.
- Environment-variable gating and the PIN prompt are prototypes; they should become
  FreeRDP settings/CLI options with the standard authentication callback.
- The inner TLS handshake uses `SSL_VERIFY_NONE`; the outer TLS connection to the
  gateway is verified separately.
- RD Connection Broker redirection is not implemented; connect to the real session
  host when the profile points to a broker.
- Auto-logon in the target session relies on Windows `CERT_CREDENTIAL_INFO`
  marshalling (`CredMarshalCredential`), which exists only in the `_WIN32` build; on
  Linux the user logs on with the redirected smart card at the session logon screen.
- Some corporate KDC deployments sign PKINIT CMS data with SHA-1; OpenSSL may need
  `rh-allow-sha1-signatures = yes`.
- `kdc-url` currently overrides `pkinit_kdc_hostname` with the proxy name; a full krb5
  configuration can be used instead.

## License

The fork keeps the upstream Apache-2.0 license.
