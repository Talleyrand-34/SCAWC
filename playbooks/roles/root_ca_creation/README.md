# Root CA Creation Role

This role creates a root Certificate Authority (CA) that can be used to sign intermediate CA certificates.

## Variables

- `ca_root`: Root directory for the CA files
- `root_ca_name`: Name for the root CA certificate and key files (default: "ca")
- Distinguished Name variables (from group_vars/all.yaml)

## Files Created

- `{{ ca_root }}/private/{{ root_ca_name }}.key.pem`: Root CA private key
- `{{ ca_root }}/certs/{{ root_ca_name }}.cert.pem`: Root CA certificate
- `{{ ca_root }}/openssl.cnf`: Root CA OpenSSL configuration
- Directory structure: certs/, crl/, newcerts/, private/
- Backwards compatibility symlinks for ca.cert.pem and ca.key.pem when root_ca_name != "ca"

## Usage

Include this role in your playbook before creating intermediate CAs.