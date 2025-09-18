# Intermediate CA Creation Role

This role creates an intermediate Certificate Authority (CA) that is signed by the root CA.

## Variables

- `ca_root`: Root directory for the root CA files
- `int_root`: Directory for the intermediate CA files
- `root_ca_name`: Name of the root CA certificate (default: "ca")
- `intermediate_ca_name`: Name for the intermediate CA certificate and key files (default: "intermediate")
- Distinguished Name variables (from group_vars/all.yaml)

## Files Created

- `{{ int_root }}/private/{{ intermediate_ca_name }}.key.pem`: Intermediate CA private key
- `{{ int_root }}/certs/{{ intermediate_ca_name }}.cert.pem`: Intermediate CA certificate
- `{{ int_root }}/csr/{{ intermediate_ca_name }}.csr.pem`: Intermediate CA certificate signing request
- `{{ int_root }}/certs/ca-chain.cert.pem`: CA chain file (intermediate + root)
- `{{ int_root }}/openssl.cnf`: Intermediate CA OpenSSL configuration
- Directory structure: certs/, crl/, csr/, newcerts/, private/
- Backwards compatibility symlinks when intermediate_ca_name != "intermediate"

## Usage

Include this role in your playbook after creating the root CA.