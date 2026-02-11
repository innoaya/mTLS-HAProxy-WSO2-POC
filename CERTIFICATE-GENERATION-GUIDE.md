# Certificate & Key Generation Guide

This document explains every certificate and key generated for the PCAS mTLS POC — what each command does, why it's needed, and how the files relate to each other.

---

## Certificate Chain Overview

```
┌─────────────────────────────────────────┐
│  test_ca.key  +  test_ca.crt            │  ← Root CA (mock "PayNet")
│  (Self-signed Certificate Authority)    │
└──────────────┬──────────────────────────┘
               │ signs
       ┌───────┴────────┐
       │                │
       ▼                ▼
┌──────────────┐  ┌──────────────┐
│ server.crt   │  │client_test.crt│
│ (HAProxy)    │  │ (Client)     │
│ + server.key │  │ + client_test│
│              │  │   .key       │
└──────────────┘  └──────────────┘
```

---

## Part 1: Certificate Authority (Mock "PayNet" CA)

The CA acts as the trusted root. In production, this would be the real Payment Network Root/Intermediate CA.

### 1.1 Generate CA Private Key

```bash
openssl genrsa -out certs/test_ca.key 2048
```

| Detail | Value |
|--------|-------|
| **Command** | `openssl genrsa` |
| **Purpose** | Generate an RSA private key for the Certificate Authority |
| **Output** | `certs/test_ca.key` |
| **Key Size** | 2048 bits — industry standard minimum for RSA |
| **Why** | The CA needs a private key to digitally sign other certificates. This key must be kept secret — anyone with it can issue certificates that your system trusts. |

### 1.2 Generate CA Self-Signed Certificate

```bash
openssl req -x509 -new -nodes -key certs/test_ca.key -sha256 -days 3650 -out certs/test_ca.crt \
  -subj "/CN=Test-PayNet-CA/O=Test Payment Network Certificate Authority/C=US"
```

| Detail | Value |
|--------|-------|
| **Command** | `openssl req -x509` |
| **Purpose** | Create a self-signed root CA certificate |
| **Output** | `certs/test_ca.crt` |
| **Validity** | 3650 days (10 years) |
| **Hash** | SHA-256 |

**Flag Breakdown:**

| Flag | Meaning |
|------|---------|
| `-x509` | Output a self-signed certificate instead of a CSR |
| `-new` | Generate a new certificate request |
| `-nodes` | No DES encryption on the private key (no passphrase) |
| `-key certs/test_ca.key` | Use this private key to sign the certificate |
| `-sha256` | Use SHA-256 hash algorithm for signing |
| `-days 3650` | Certificate valid for 10 years |
| `-subj "/CN=.../O=.../C=..."` | Set the certificate subject (CN=Common Name, O=Organization, C=Country) |

**Why:** A CA certificate is the trust anchor. HAProxy will use this cert (`client_trust.crt`, which is a copy of `test_ca.crt`) to verify that incoming client certificates were signed by a trusted authority.

---

## Part 2: Server Certificate (HAProxy Identity)

The server certificate is what HAProxy presents to clients during the TLS handshake. It proves the server's identity.

### 2.1 Generate Server Private Key

```bash
openssl genrsa -out certs/server.key 2048
```

| Detail | Value |
|--------|-------|
| **Command** | `openssl genrsa` |
| **Purpose** | Generate an RSA private key for the server (HAProxy) |
| **Output** | `certs/server.key` |
| **Key Size** | 2048 bits |
| **Why** | HAProxy needs its own private key for TLS. During the TLS handshake, HAProxy uses this key to prove it owns the server certificate. The client encrypts data with the server's public key, and only this private key can decrypt it. |

### 2.2 Create Server Certificate Config (with SAN)

```bash
cat > certs/server_ext.cnf << 'EOF'
[req]
distinguished_name = req_distinguished_name
req_extensions = v3_req
prompt = no

[req_distinguished_name]
CN = apigw.example.com
O = Test Organization
C = US

[v3_req]
subjectAltName = @alt_names

[alt_names]
DNS.1 = apigw.example.com
DNS.2 = localhost
IP.1 = 127.0.0.1
EOF
```

| Detail | Value |
|--------|-------|
| **Purpose** | Define Subject Alternative Names (SAN) for the server certificate |
| **Output** | `certs/server_ext.cnf` |
| **Why** | Modern browsers and curl require SAN entries. Without SANs, the certificate will be rejected even if the Common Name (CN) matches. We include `localhost` and `127.0.0.1` so the cert works when testing locally. |

**SAN Entries Explained:**

| Entry | Why |
|-------|-----|
| `DNS.1 = apigw.example.com` | The primary hostname clients will connect to |
| `DNS.2 = localhost` | Allows testing via `https://localhost` |
| `IP.1 = 127.0.0.1` | Allows testing via `https://127.0.0.1` |

### 2.3 Generate Server CSR (Certificate Signing Request)

```bash
openssl req -new -key certs/server.key -out certs/server.csr -config certs/server_ext.cnf
```

| Detail | Value |
|--------|-------|
| **Command** | `openssl req -new` |
| **Purpose** | Create a Certificate Signing Request for the server |
| **Output** | `certs/server.csr` |
| **Why** | A CSR is a formal request to have a certificate signed by a CA. It contains the server's public key and identity information (CN, O, C). The CSR is then submitted to the CA for signing. Think of it as a "please sign my certificate" form. |

**Flag Breakdown:**

| Flag | Meaning |
|------|---------|
| `-new` | Create a new CSR |
| `-key certs/server.key` | Use the server's private key (the public key is extracted from it) |
| `-config certs/server_ext.cnf` | Use the config file for subject and SAN extensions |

### 2.4 Sign Server CSR with CA

```bash
openssl x509 -req -in certs/server.csr \
  -CA certs/test_ca.crt -CAkey certs/test_ca.key -CAcreateserial \
  -out certs/server.crt -days 365 -sha256 \
  -extfile certs/server_ext.cnf -extensions v3_req
```

| Detail | Value |
|--------|-------|
| **Command** | `openssl x509 -req` |
| **Purpose** | Sign the server CSR with the CA, producing the server certificate |
| **Output** | `certs/server.crt` |
| **Validity** | 365 days (1 year) |

**Flag Breakdown:**

| Flag | Meaning |
|------|---------|
| `-req` | Input is a CSR (not an existing certificate) |
| `-in certs/server.csr` | The CSR to sign |
| `-CA certs/test_ca.crt` | The CA certificate to sign with |
| `-CAkey certs/test_ca.key` | The CA's private key (needed to create the signature) |
| `-CAcreateserial` | Auto-create a serial number file (`test_ca.srl`) if it doesn't exist |
| `-days 365` | Certificate valid for 1 year |
| `-sha256` | Use SHA-256 hash |
| `-extfile certs/server_ext.cnf -extensions v3_req` | Include the SAN extensions from the config |

**Why:** The CA signing the server cert establishes trust. When a client connects to HAProxy, it receives `server.crt`. If the client trusts the CA (`test_ca.crt`), it will trust the server.

### 2.5 Create Server Identity Bundle

```bash
cat certs/server.key certs/server.crt > certs/server_identity.pem
```

| Detail | Value |
|--------|-------|
| **Purpose** | Combine the server private key and certificate into one PEM file |
| **Output** | `certs/server_identity.pem` |
| **Why** | HAProxy requires the private key and certificate in a **single file** for its `crt` directive. This bundle allows HAProxy to both prove its identity (certificate) and perform TLS decryption (private key). |

---

## Part 3: Client Certificate (Test Client)

The client certificate is what `curl` or Postman presents to HAProxy during the mTLS handshake. It proves the client's identity.

### 3.1 Generate Client Private Key

```bash
openssl genrsa -out certs/client_test.key 2048
```

| Detail | Value |
|--------|-------|
| **Command** | `openssl genrsa` |
| **Purpose** | Generate an RSA private key for the client |
| **Output** | `certs/client_test.key` |
| **Key Size** | 2048 bits |
| **Why** | The client needs its own private key for mTLS. During the handshake, the client proves ownership of its certificate by signing a challenge with this key. In production, this would be the Payment Network's client-side key. |

### 3.2 Generate Client CSR

```bash
openssl req -new -key certs/client_test.key -out certs/client_test.csr \
  -subj "/CN=TestClient01/O=Test Client/C=US"
```

| Detail | Value |
|--------|-------|
| **Command** | `openssl req -new` |
| **Purpose** | Create a Certificate Signing Request for the client |
| **Output** | `certs/client_test.csr` |
| **Why** | Same concept as the server CSR — this is a request to have the client's identity signed by the CA. The CN `TestClient01` identifies this specific client. |

### 3.3 Sign Client CSR with CA

```bash
openssl x509 -req -in certs/client_test.csr \
  -CA certs/test_ca.crt -CAkey certs/test_ca.key -CAcreateserial \
  -out certs/client_test.crt -days 365 -sha256
```

| Detail | Value |
|--------|-------|
| **Command** | `openssl x509 -req` |
| **Purpose** | Sign the client CSR with the CA, producing the client certificate |
| **Output** | `certs/client_test.crt` |
| **Validity** | 365 days (1 year) |

**Flag Breakdown:**

| Flag | Meaning |
|------|---------|
| `-req` | Input is a CSR |
| `-in certs/client_test.csr` | The client CSR to sign |
| `-CA certs/test_ca.crt` | The CA certificate |
| `-CAkey certs/test_ca.key` | The CA's private key |
| `-CAcreateserial` | Auto-manage serial numbers |
| `-days 365` | Valid for 1 year |
| `-sha256` | SHA-256 hash algorithm |

**Why:** By signing the client cert with the same CA, HAProxy can verify the client's identity. When HAProxy receives a client cert during mTLS, it checks if it was signed by a CA in its `ca-file` (which is `client_trust.crt` = `test_ca.crt`).

---

## Part 4: Client Trust Store

```bash
cp certs/test_ca.crt certs/client_trust.crt
```

| Detail | Value |
|--------|-------|
| **Purpose** | Create the trust store that HAProxy uses to verify client certificates |
| **Output** | `certs/client_trust.crt` |
| **Why** | HAProxy's `ca-file` directive points to this file. It contains the CA certificate(s) that HAProxy trusts for client authentication. Any client presenting a cert signed by this CA will be accepted. In production, this would contain the real Payment Network Root/Intermediate CA. |

---

## Complete Generation Sequence

Here's the entire generation process in order:

```bash
# === PART 1: Certificate Authority ===
openssl genrsa -out certs/test_ca.key 2048
openssl req -x509 -new -nodes -key certs/test_ca.key -sha256 -days 3650 \
  -out certs/test_ca.crt -subj "/CN=Test-PayNet-CA/O=Test Payment Network Certificate Authority/C=US"

# === PART 2: Server Certificate ===
openssl genrsa -out certs/server.key 2048
openssl req -new -key certs/server.key -out certs/server.csr -config certs/server_ext.cnf
openssl x509 -req -in certs/server.csr -CA certs/test_ca.crt -CAkey certs/test_ca.key \
  -CAcreateserial -out certs/server.crt -days 365 -sha256 \
  -extfile certs/server_ext.cnf -extensions v3_req
cat certs/server.key certs/server.crt > certs/server_identity.pem

# === PART 3: Client Certificate ===
openssl genrsa -out certs/client_test.key 2048
openssl req -new -key certs/client_test.key -out certs/client_test.csr \
  -subj "/CN=TestClient01/O=Test Client/C=US"
openssl x509 -req -in certs/client_test.csr -CA certs/test_ca.crt -CAkey certs/test_ca.key \
  -CAcreateserial -out certs/client_test.crt -days 365 -sha256

# === PART 4: Trust Store ===
cp certs/test_ca.crt certs/client_trust.crt
```

---

## File Summary

| File | Type | Generated By | Used By | Purpose |
|------|------|-------------|---------|---------|
| `test_ca.key` | Private Key | `genrsa` | CA signing operations | Signs server and client certificates |
| `test_ca.crt` | Certificate | `req -x509` | HAProxy (as `client_trust.crt`) | Root of trust for the entire chain |
| `server.key` | Private Key | `genrsa` | HAProxy (inside `server_identity.pem`) | TLS decryption and identity proof |
| `server.csr` | CSR | `req -new` | CA signing step | Intermediate artifact — can be deleted after signing |
| `server.crt` | Certificate | `x509 -req` | HAProxy (inside `server_identity.pem`) | Proves server identity to clients |
| `server_ext.cnf` | Config | manual | `req` and `x509` commands | Defines SAN extensions for the server cert |
| `server_identity.pem` | Bundle | `cat` | HAProxy `crt` directive | Combined key+cert for HAProxy TLS termination |
| `client_test.key` | Private Key | `genrsa` | curl/Postman `--key` flag | Client proves ownership of its certificate |
| `client_test.csr` | CSR | `req -new` | CA signing step | Intermediate artifact — can be deleted after signing |
| `client_test.crt` | Certificate | `x509 -req` | curl/Postman `--cert` flag | Proves client identity to HAProxy |
| `client_trust.crt` | Certificate | `cp` | HAProxy `ca-file` directive | Trust store for verifying client certificates |
| `test_ca.srl` | Serial | `x509 -CAcreateserial` | OpenSSL internal | Tracks serial numbers for signed certs |

---

## Glossary

| Term | Definition |
|------|-----------|
| **Private Key** | A secret cryptographic key. Used to decrypt data and create digital signatures. Never share this. |
| **Certificate (CRT)** | A public document containing a public key + identity info + CA signature. Safe to share. |
| **CSR** | Certificate Signing Request — a file you send to a CA asking them to sign your public key and identity. |
| **CA** | Certificate Authority — a trusted entity that signs certificates. |
| **PEM** | Privacy-Enhanced Mail format — base64-encoded certificate/key wrapped in `-----BEGIN/END-----` headers. |
| **SAN** | Subject Alternative Name — additional hostnames/IPs a certificate is valid for. |
| **mTLS** | Mutual TLS — both client AND server present certificates to authenticate each other. |
| **TLS** | Transport Layer Security — only the server presents a certificate (one-way). |
| **Self-signed** | A certificate signed by its own private key (no external CA). Used for root CAs. |
