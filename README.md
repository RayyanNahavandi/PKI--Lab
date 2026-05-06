# PKI Lab — Two-Tier Certificate Authority with OpenSSL

A hands-on implementation of a Public Key Infrastructure (PKI) using OpenSSL, demonstrating real-world certificate management concepts used in enterprise environments.

## Architecture

Root CA (10 years)
    └── Intermediate CA (5 years)
            └── Server Certificate — rayyanpki.com (1 year)

## What This Project Demonstrates

- Designed and deployed a two-tier PKI hierarchy using OpenSSL
- Generated a self-signed Root CA with AES-256 encrypted private key (4096-bit RSA)
- Created an Intermediate CA and signed it using the Root CA, establishing a chain of trust
- Issued an end-entity server certificate signed by the Intermediate CA
- Verified the full certificate chain from server certificate back to Root CA
- Configured CA policy enforcement including country, state, and organization matching

## Technologies Used

- OpenSSL 3.6.2
- RSA 4096-bit / 2048-bit key pairs
- AES-256 private key encryption
- SHA-256 signing algorithm
- X.509 v3 certificate extensions

## Key Concepts Covered

- Certificate Authority hierarchy and chain of trust
- Certificate Signing Requests (CSR)
- Public/private key pairs and certificate lifecycle
- CA policy enforcement
- Real-world PKI patterns used in enterprise encryption and HSM environments

## How to Verify the Certificate Chain

openssl verify -CAfile root-ca/certs/root.cert.pem \
  -untrusted intermediate-ca/certs/intermediate.cert.pem \
  intermediate-ca/certs/server.cert.pem

Expected output: server.cert.pem: OK
