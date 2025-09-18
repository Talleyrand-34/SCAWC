# Domain Certificate Creation Role

This role creates SSL/TLS certificates for domains using an existing intermediate CA.

## Variables

### Required Variables
- `int_root`: Directory for the intermediate CA files
- `server_domain`: The primary domain for the certificate
- `server_subj`: Subject line for the certificate (DN format)

### Optional Variables
- `cert_identifier`: Custom identifier for the certificate (default: timestamp)
- `cert_base_cn`: Base common name for certificates (default: server_domain)
- `use_exact_cn`: Use exact CN without modification (default: false)
- `san_domains`: List of Subject Alternative Names (SANs) for the certificate
- `cleanup_config`: Clean up temporary config after creation (default: true)
- `revoke_existing`: Revoke existing certificates with same subject (default: false)

### Distinguished Name Variables
From group_vars/all.yaml:
- `countryName_default`
- `stateOrProvinceName_default`
- `organizationName_default`
- `organizationalUnitName_default`
- `emailAddress_default`

## Files Created

- `{{ int_root }}/private/{{ cert_filename }}.key.pem`: Encrypted private key
- `{{ int_root }}/private/{{ cert_filename }}.key`: Unencrypted private key
- `{{ int_root }}/certs/{{ cert_filename }}.cert.pem`: Certificate in PEM format
- `{{ int_root }}/certs/{{ cert_filename }}.cert`: Certificate in DER format
- `{{ int_root }}/csr/{{ cert_filename }}.csr.pem`: Certificate signing request

## Features

### Certificate Naming
- Uses `cert_base_cn-cert_identifier` format for filenames
- Automatic timestamp-based naming if no identifier provided
- Collision avoidance with random CN prefixes (unless `use_exact_cn` is true)

### Subject Alternative Names (SANs)
- Supports multiple domains in `san_domains` list
- Automatically configures OpenSSL for SAN extensions
- Temporary configuration cleanup after certificate creation

### Certificate Management
- Handles duplicate subject detection and optional revocation
- Flexible policy configuration for certificate creation
- Supports both encrypted and unencrypted private key formats

## Usage

```yaml
- name: Create domain certificate
  hosts: localhost
  gather_facts: no
  vars:
    server_domain: "example.com"
    san_domains:
      - "www.example.com"
      - "api.example.com"
    cert_identifier: "web-server"
  roles:
    - domain_cert_creation
```

## Prerequisites

- Root CA and Intermediate CA must be created first
- OpenSSL configuration templates must be available
- Proper directory structure in `int_root`