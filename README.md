# VCF Infrastructure Services Appliance

The **VCF Infrastructure Services (VIS) Appliance** is an Ubuntu-based virtual appliance that provides key infrastructure services for accelerating VMware Cloud Foundation (VCF) 9.1 lab and proof-of-concept deployments. VIS includes a user-friendly web management interface that allows users to quickly get started without requiring in-depth knowledge of the underlying services.

[Download VIS v1.0.6](https://github.com/lamw/vcf-infrastructure-service-appliance/releases/tag/v1.0.6). The appliance is supplied as four OVA parts with checksums, alongside a signed offline update bundle. See the [deployment instructions](docs/deploy.md) and [upgrade guidance](docs/usage.md#upgrading-to-v1-0-6).

![VIS Appliance service summary](docs/images/vis-service-summary.png)

VIS includes the following capabilities:

- Locally bundled UI assets for air-gapped management without external CDN requests
- Software Depot for hosting VCF software binaries
- SFTP Backup server for configuring VCF backups
- Container Registry for vSphere Supervisor and vSphere Kubernetes Service (VKS) workflows
- LDAP Provider for traditional VCF Single Sign-On (SSO) integration
- OIDC Provider for modern VCF SSO federation
- DNS Server for lab hostname and reverse lookup records
- NTP Server for VCF appliances, ESX hosts, and supporting lab systems
- DHCP Server for appliance-managed lab network addressing
- Key Management Service for KMIP-compatible encryption workflows
- Shared TLS certificate management for all supported services
- Basic appliance health and storage visibility
- Configuration export/import for repeatable VIS deployments
- Appliance updates from the VIS UI or `vis-update` command
- Optional outbound HTTP/HTTPS proxy with authentication for VCFDT downloads and online updates

New appliance builds stage Keycloak 26.8.3 and Harbor v2.16.0 and apply Ubuntu
package updates, including kernel updates that require new packages. See the
[security update tracking issue](https://github.com/lamw/vcf-infrastructure-service-appliance/issues/38)
and [build and maintenance notes](docs/build.md).
