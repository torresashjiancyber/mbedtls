# Software Bill of Materials (SBOM)

## Third-Party Dependencies

### Project Everest / HACL* - Curve25519 Implementation

- **Name**: HACL* (High-Assurance Cryptographic Library)
- **Source**: https://github.com/project-everest/hacl-star
- **Location**: `3rdparty/everest/`
- **License**: Apache 2.0
- **Description**: Formally verified implementation of Curve25519-based handshakes
- **Package URL**: `pkg:github/project-everest/hacl-star`
- **Build Tools**:
  - F* version: 059db0c8
  - KreMLin version: 916c37ac
- **Notes**: 
  - C code automatically derived from verified F* implementation
  - Vendored/snapshot code without explicit version tracking
  - Generated from `hacl-star/code/curve25519`

## Version Information

- **mbedTLS Version**: 3.0.0
- **Release Date**: 2021-07
