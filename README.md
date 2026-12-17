# Portainer product security

This repository publishes security information for Portainer releases:

- **VEX files** that tell your vulnerability scanner which CVEs reported against Portainer images do not affect Portainer.
- **CVE status** for each supported release line: the CVEs that remain in the latest patch release, and how each one is being handled.
- **How to report a vulnerability** in Portainer: see [SECURITY.md](SECURITY.md).

## What is available

| Release line | VEX file | CVE status |
| -- | -- | -- |
| Portainer 2.45 LTS | [`vex/2.45/portainer.openvex.json`](vex/2.45/portainer.openvex.json) | [`status/2.45.md`](status/2.45.md) |
| Portainer 3.x | Not yet available | Not yet available |

For which releases are supported, and for how long, see the [Portainer lifecycle policy](https://docs.portainer.io/start/lifecycle). Security fixes are released for supported versions only. If you are on a release that is no longer supported, upgrade to the latest patch of a supported release and scan again.

Each release line has one VEX file. It is updated in place, so its URL does not change between patch releases. One file covers these images on that line:

- `portainer/portainer-ee` (Business Edition server)
- `portainer/portainer-ce` (Community Edition server)
- `portainer/agent`
- `portainer/compose-unpacker`
- `portainer/portainer-updater`

The `portainer/kubectl-shell` images, including the FIPS variant, are not covered by the VEX file. They are built from upstream kubectl and Helm releases, and their CVEs are listed as residual in the CVE status for the release line.

The VEX file is checked against the latest patch release of its line, which is named in the CVE status for that line. Its statements are not guaranteed to hold for older patch releases. If you run an older patch, upgrade to the latest patch before applying the VEX file.

## What a VEX file is

A VEX (Vulnerability Exploitability eXchange) file lists vulnerabilities that scanners report against an image, together with a statement on whether the product is affected. Our files use the [OpenVEX](https://openvex.dev/) format.

Scanners match library versions, not code paths. They report a CVE whenever a vulnerable version of a library is present in the image, even when Portainer never runs the vulnerable code. A VEX file lets your scanner exclude those findings.

Every statement in our VEX files has the status `not_affected`. This means one of the following:

- the vulnerable code is not included in the image, or
- Portainer never calls the vulnerable code.

The reason for each statement is in its `impact_statement` field.

`not_affected` is not the same as fixed. The library version in the image has not changed. We upgrade a library when it is safe to do so, and when we do, the statement is no longer needed.

## Scanning Portainer images with a VEX file

Download the VEX file for your release line:

```bash
curl -O https://raw.githubusercontent.com/portainer/product-security/main/vex/2.45/portainer.openvex.json
```

Then pass it to your scanner. Replace `<VERSION>` with the latest patch release of your line, as named in its [CVE status](status/2.45.md) (for example `2.45.6`), and use the image you run. Do not apply the file to an older patch release: a CVE it marks `not_affected` in the latest patch may still affect an older one.

**Docker Scout**

```bash
docker scout cves registry://portainer/portainer-ee:<VERSION> --platform linux/amd64 \
  --vex-location ./portainer.openvex.json --vex-author '.*'
```

Docker Scout only applies VEX statements authored by Docker unless you pass `--vex-author`.

**Trivy**

```bash
trivy image --platform linux/amd64 --vex ./portainer.openvex.json portainer/portainer-ee:<VERSION>
```

**Grype**

```bash
grype portainer/portainer-ee:<VERSION> --platform linux/amd64 --vex ./portainer.openvex.json
```

Scan for the platform you actually run (for example `linux/amd64`). Results differ between platforms.

## What the VEX files do not cover

- **Vulnerabilities in Portainer's own code.** These are fixed in a patch release and published as [GitHub security advisories](https://github.com/portainer/portainer/security/advisories).
- **Your Docker Engine, Kubernetes, container runtime or host operating system.** Many scanner findings in Docker libraries (for example `github.com/docker/docker`) are in the Docker daemon. Portainer includes only the client side of these libraries; the daemon runs on your hosts and is not part of the Portainer image. Patching those components is your responsibility under our [shared-responsibility model](https://docs.portainer.io/advanced/security).

## SBOM and provenance

Portainer images carry an SPDX software bill of materials (SBOM) and SLSA provenance, which you can read with Docker. Use the platform-specific tag (for example `<VERSION>-linux-amd64`); the multi-platform tag does not return them.

```bash
docker buildx imagetools inspect portainer/portainer-ee:<VERSION>-linux-amd64 --format "{{ json .SBOM.SPDX }}"
docker buildx imagetools inspect portainer/portainer-ee:<VERSION>-linux-amd64 --format "{{ json .Provenance.SLSA }}"
```

The SBOM lists Go dependencies. The web interface's npm packages are compiled into the Portainer binary and are not listed.

## Reporting a vulnerability

Do not report security vulnerabilities through public GitHub issues. See [SECURITY.md](SECURITY.md) for how to report one.

If a CVE your scanner reports is not explained by the VEX file or the CVE status for your release, and you are a Business Edition customer, open a support ticket with the version, edition, image, scanner output and CVE IDs.

## Related

- [Portainer lifecycle policy](https://docs.portainer.io/start/lifecycle)
- [Portainer security and compliance](https://docs.portainer.io/advanced/security)
- [Portainer security advisories](https://github.com/portainer/portainer/security/advisories)
