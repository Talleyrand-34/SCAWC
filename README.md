# Certificate Authority Ansible Playbooks

This repository contains Ansible playbooks for creating and managing a complete Certificate Authority (CA) infrastructure with root CA, intermediate CA, and domain certificate generation.

## Playbook Execution Order

The playbooks must be executed in the following order:

1. **`root_ca_creation.yaml`** - Creates the root Certificate Authority
2. **`intermediate_ca_creation.yaml`** - Creates an intermediate CA signed by the root CA
3. **`domain_cert_creation.yaml`** - Creates domain certificates signed by the intermediate CA

## Configuration Variables

All configuration is centralized in `playbooks/group_vars/all.yaml`. Key variables include:

### Directory Structure
- `root_dir`: Base directory (defaults to current working directory)
- `ca_root`: Root CA output directory (`{{ root_dir }}/out`)
- `int_root`: Intermediate CA directory (`{{ ca_root }}/intermediate`)

### CA Names
- `root_ca_name`: Name for root CA files (default: "ca")
- `intermediate_ca_name`: Name for intermediate CA files (default: "webCA")

### Distinguished Name (DN) Defaults
- `countryName_default`: Country code (default: "ES")
- `stateOrProvinceName_default`: State/Province (default: "Galicia")
- `localityName_default`: City/Locality (default: "TTT")
- `organizationName_default`: Organization name (default: "TTT")
- `organizationalUnitName_default`: Organizational unit (default: "TTT")
- `commonName_default`: Root CA common name (default: "CA")
- `commonName_intermediate_default`: Intermediate CA common name (default: "CA2")
- `emailAddress_default`: Email address (default: "a@a.ex")

### Domain Certificate Variables
- `server_domain`: Primary domain for certificates (default: "example.es")
- `san_domains`: Subject Alternative Names array (default: ["example.es", "*.example.es", "*.*.example.es"])
- `cert_identifier`: Certificate identifier for filename (default: "tds.es")
- `cert_base_cn`: Optional custom base name for certificate files

### Advanced Certificate Options
- `use_exact_cn`: Use exact CN without random prefix (default: false)
- `revoke_existing`: Revoke existing certificates with same subject (default: false)
- `cleanup_config`: Clean up temporary config sections after cert creation (default: true)

## Usage

### 1. Configure Variables
Edit `playbooks/group_vars/all.yaml` to match your organization's requirements:

```yaml
# Example customization
countryName_default: "US"
stateOrProvinceName_default: "California"
localityName_default: "San Francisco"
organizationName_default: "My Company"
server_domain: "mycompany.com"
san_domains: ["mycompany.com", "*.mycompany.com", "api.mycompany.com"]
```

### 2. Execute Playbooks in Order

```bash
# 1. Create Root CA
ansible-playbook playbooks/root_ca_creation.yaml

# 2. Create Intermediate CA
ansible-playbook playbooks/intermediate_ca_creation.yaml

# 3. Create Domain Certificates
ansible-playbook playbooks/domain_cert_creation.yaml
```

### 3. Password Requirements

**Important**: OpenSSL will prompt for passwords during each stage:

- **Root CA stage**: You'll be prompted to set a password for the root CA private key
- **Intermediate CA stage**: You'll be prompted to:
  - Set a password for the intermediate CA private key
  - Enter the root CA password to sign the intermediate certificate
- **Domain certificate stage**: You'll be prompted to:
  - Set a password for the domain certificate private key
  - Enter the intermediate CA password to sign the domain certificate

Keep these passwords secure and document them appropriately for your organization.

## Variable Effects by Stage

### Stage 1: Root CA Creation
**Variables Used:**
- `ca_root`: Output directory for root CA files
- `root_ca_name`: Root CA certificate and key filename
- Distinguished Name variables (C, ST, L, O, OU, CN, emailAddress)

**Output:**
- Root CA private key: `out/private/{{ root_ca_name }}.key.pem`
- Root CA certificate: `out/certs/{{ root_ca_name }}.cert.pem`
- OpenSSL configuration: `out/openssl.cnf`

### Stage 2: Intermediate CA Creation
**Variables Used:**
- `int_root`: Intermediate CA directory
- `intermediate_ca_name`: Intermediate CA certificate and key filename
- `commonName_intermediate_default`: CN for intermediate CA
- All root CA variables (for signing)

**Output:**
- Intermediate CA private key: `out/intermediate/private/{{ intermediate_ca_name }}.key.pem`
- Intermediate CA certificate: `out/intermediate/certs/{{ intermediate_ca_name }}.cert.pem`
- CA chain file: `out/intermediate/certs/ca-chain.cert.pem`
- Intermediate OpenSSL config: `out/intermediate/openssl.cnf`

### Stage 3: Domain Certificate Creation
**Variables Used:**
- `server_domain`: Primary domain name
- `san_domains`: Subject Alternative Names
- `cert_identifier`: Certificate filename identifier
- `server_subj`: Complete subject string for certificate
- `use_exact_cn`, `revoke_existing`, `cleanup_config`: Behavior options

**Output:**
- Domain private key: `out/intermediate/private/{{ cert_filename }}.key.pem`
- Domain certificate: `out/intermediate/certs/{{ cert_filename }}.cert.pem`
- Unencrypted key: `out/intermediate/private/{{ cert_filename }}.key`
- DER format certificate: `out/intermediate/certs/{{ cert_filename }}.cert`

## File Structure After Completion

```
out/
├── certs/
│   └── ca.cert.pem                    # Root CA certificate
├── private/
│   └── ca.key.pem                     # Root CA private key
├── openssl.cnf                        # Root CA OpenSSL config
├── index.txt                          # Root CA certificate database
├── serial                             # Root CA serial number file
└── intermediate/
    ├── certs/
    │   ├── webCA.cert.pem            # Intermediate CA certificate
    │   ├── ca-chain.cert.pem         # Full certificate chain
    │   └── {{ cert_filename }}.cert.pem  # Domain certificate
    ├── private/
    │   ├── webCA.key.pem             # Intermediate CA private key
    │   └── {{ cert_filename }}.key.pem   # Domain certificate private key
    ├── csr/
    │   ├── webCA.csr.pem             # Intermediate CA CSR
    │   └── {{ cert_filename }}.csr.pem   # Domain certificate CSR
    ├── openssl.cnf                   # Intermediate CA OpenSSL config
    ├── index.txt                     # Intermediate CA certificate database
    └── serial                        # Intermediate CA serial number file
```

## Security Notes

- Private keys are created with appropriate permissions (0400)
- Certificates are created with read-only permissions (0444)
- All private keys are encrypted and require passwords
- The intermediate CA is used for signing end-entity certificates, keeping the root CA offline-capable
- Certificate serial numbers start from 1000 and increment automatically