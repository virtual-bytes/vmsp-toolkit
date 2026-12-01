<p align="center">
  <img src="docs/banner.png" alt="VMSP Toolkit: troubleshoot VMSP and VCF 9" width="800">
</p>

<h1 align="center">VMSP Toolkit</h1>

<p align="center">
  <strong>One appliance for looking after VCF Management Services and the VCF 9 stack around it.</strong><br>
  Health checks, troubleshooting, STIG and image scans, and VCF infrastructure checks. By <a href="https://virtualbytes.io">Virtual Bytes</a>.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/virtual-bytes/vmsp-toolkit?label=download&color=2dd4bf"></a>
  <img alt="VCF 9.1.1 | 9.1.2" src="https://img.shields.io/badge/VCF-9.1.1%20%7C%209.1.2-5b8def">
  <img alt="vSphere 9" src="https://img.shields.io/badge/vSphere-9.0%20or%20later-5b8def">
  <img alt="Labs and PoC" src="https://img.shields.io/badge/for-labs%20%26%20PoC-f5a524">
</p>

> [!WARNING]
> **For labs and proofs of concept.** VMSP Toolkit is a community tool, provided as is, and is not affiliated with, endorsed by or supported by Broadcom (VMware).
> The appliance holds admin kubeconfigs for your management plane. Keep its network access tight.

This repository carries **releases and documentation only**. The appliance is distributed as an OVA; the source is not published.

---

## Why VMSP Toolkit

VCF 9 runs VCF Operations, fleet management and friends on a Kubernetes runtime (VMSP, which Broadcom calls *VCF services runtime* from 9.1.2). When something in it goes wrong you end up on the nodes with `kubectl`, reading pods, events and certificates one at a time, and then checking SDDC Manager, vCenter, NSX and ESXi separately. VMSP Toolkit puts all of that on one page, read-only by default, and tells you what needs attention first.

| | |
| --- | --- |
| 🩺 **Health** | Unhealthy pods with one-click diagnose and logs, package deployments, connectivity probes and a known-issues rulebook that shows the lines that matched. |
| 🕸️ **Topology** | One card per namespace: services on the left, the workloads they select on the right. Problems first, hover to trace a path. |
| 🔐 **Certificates** | Expiry across the platform, with cert-manager reissue where it applies. |
| 📏 **Worker rightsizing** | Follows a worker rollout live: stage, old and new workers, drains and the PodDisruptionBudgets holding them up. |
| ✅ **Compliance** | DISA Kubernetes STIG scan with node evidence and `.ckl` export for STIG Viewer. |
| 🛡️ **Vulnerabilities** | Trivy scans across the platform's images, risk acceptances, trends, drift and SBOM export. |
| 🏗️ **VCF Infrastructure** | SDDC Manager, vCenter, NSX and ESXi: time and DNS, certificate and password expiry, backups, platform health, upgrade readiness and a hardening baseline. Read-only. |
| 🧰 **On the console** | `kubectl`, `k9s`, `helm`, `yq`, `jq`, `govc`, `trivy`, `tcpdump`, `dig` and friends, plus `toolkit` for the menu and `vmsp-doctor` for a quick health check. |

Everything runs on the appliance. The web UI loads nothing from the internet, and the appliance calls out nowhere except the vulnerability database download you start yourself.

<p align="center">
  <img src="docs/overview.png" alt="The Overview page (demo data)" width="800">
</p>

## What's new in 3.1.0

The short version: **this is the last time you redeploy to move up a version.**

- 🔄 **Updates in place.** New releases come as a signed update bundle you upload on *Settings › Update* (or `toolkit update` on the console). The appliance checks the signature and every file, shows you what will change, snapshots its state, switches over and checks it is healthy. A failed update puts the old release back by itself, and *Roll back* is there if you change your mind.
- 📦 **Settings export and import.** Instances, settings, schedules, risk acceptances and pinned host keys go into one encrypted `.tkx` file you can import on another appliance. Passwords and the appliance's own keys never go in it.
- 🔏 **Your own certificate.** *Settings › Appliance certificate* creates a key and signing request on the appliance, installs what your CA signs, or imports a PEM or `.pfx`. Anything broken is refused, and the previous certificate is kept one click (or `toolkit cert previous`) away.
- ☁️ **VCF 9.1.2.** Upgrade prechecks that work on 9.1.2, kubectl 1.35, a hint when 9.1.2 blocks the runtime's API on port 6443, and old SoS results that no longer count as a pass.
- 💾 **Logins that survive a restart**, if you tick *Remember on this appliance*. Off by default, root-only, never exported.
- 🧱 **The web UI rebuilt underneath**, with a strict content security policy and every value escaped. It looks familiar on purpose.
- 🔒 **Security hardening** from a 3.0.2 that was never published: a root password is required at deploy, pinned vCenter certificates in govc, a tighter web service sandbox, and post-quantum SSH key exchange.

<p align="center">
  <img src="docs/update.png" alt="An update bundle waiting for review on Settings › Update (demo data)" width="800">
</p>

Full notes: [RELEASE-NOTES-3.1.0.md](RELEASE-NOTES-3.1.0.md) · history: [CHANGELOG.md](CHANGELOG.md) · the long story: [the 3.1.0 post](https://virtualbytes.io/vmsp-toolkit-3-1-0/)

## Download

Get it from **[Releases](../../releases/latest)**:

| File | |
| --- | --- |
| `vmsp-toolkit-3.1.0.ova` | The appliance |
| `vmsp-toolkit-3.1.0.ova.sha256` | Its checksum |
| `vmsp-toolkit-export-3.0.py` | Carries a 3.0.1 or 3.0.2 appliance's settings to 3.1.0 |
| `vmsp-toolkit-export-3.0.py.sha256` | Its checksum |

Check the download before you deploy it:

```bash
sha256sum -c vmsp-toolkit-3.1.0.ova.sha256
```

On Windows (PowerShell):

```powershell
Get-FileHash .\vmsp-toolkit-3.1.0.ova -Algorithm SHA256
```

SHA-256 of `vmsp-toolkit-3.1.0.ova`:
`17d6ed74847ddaaa73066dab327fe6be054438a1da7624cee1d203e6509e23a2`

## What you need

- **vSphere 9** (vCenter and ESXi 9.0 or later). The VM uses virtual hardware version 22, so it does not deploy on ESXi 8.
- **2 vCPUs, 4 GB of memory, 20 GB of disk** (thin provisioning is fine).
- A port group that can reach your VMSP nodes (SSH and 6443) and, for the VCF Infrastructure pages, SDDC Manager, vCenter, NSX and ESXi over HTTPS.
- Tested against **VCF 9.1.1 and 9.1.2**.
- No internet access is needed to run it. Vulnerability database updates use the internet or an internal mirror.

## Deploy

Deploy the OVA with **Deploy OVF Template** in vCenter and fill in:

| Property | |
| --- | --- |
| Hostname | The appliance's name (FQDN). |
| IP address (CIDR), default gateway, DNS servers | For example `10.0.10.30/24`. Leave them blank for DHCP. |
| Root password | Required, at least 8 characters. Used for the web UI, the console and SSH. |
| SSH public key | Optional. Added to root's `authorized_keys`. |
| Web UI read-only mode | Optional. Turns off the actions that change something (remediation, updates, import). |
| Alert webhook URL | Optional. A Slack, Teams or generic webhook for hourly health-change alerts. |

Power it on. On first boot the appliance applies these settings and creates its own SSH host keys and a self-signed web certificate, unique to your deployment.

Then browse to `https://<appliance>:8443` and sign in as `root`. To get rid of the browser warning, put your own certificate on it under *Settings › Appliance certificate*.

On the console or over SSH, type `toolkit` for the menu or `vmsp-doctor` for a health check.

## Updating

**From 3.1.0 on:** download the update bundle (`vmsp-toolkit-update-<version>.tar`) from the release, then upload it on *Settings › Update*, read what it will change and apply it. On the console:

```bash
toolkit verify-update vmsp-toolkit-update-<version>.tar   # only shows what it would do
toolkit update --yes vmsp-toolkit-update-<version>.tar
toolkit rollback --yes                                    # back to the previous release
```

The appliance never goes looking for updates. They are files you bring, which also works on air-gapped sites.

**From 3.0.1 or 3.0.2:** 3.0.x can't take update bundles, so this one time you deploy 3.1.0 fresh and bring your settings with you. The export script only reads, so the old appliance stays as it was until you are happy with the new one.

```bash
# on the 3.0.x appliance, as root
sha256sum -c vmsp-toolkit-export-3.0.py.sha256
python3 vmsp-toolkit-export-3.0.py        # add --with-history for scan history

# on the new 3.1.0 appliance: Settings › Import, or
toolkit import vmsp-toolkit-settings-<host>-<date>.tkx
```

Then log in to VCF again from the new appliance. The import screen lists anything else it didn't bring.

## Good to know

- Every page has its own link (`#/health`, `#/topology` …). Press Ctrl+K for the command palette.
- The toolkit never weakens a PodDisruptionBudget or cordons a node by hand. If it can't read something, it says unknown, not healthy.
- The appliance sends HSTS. Once a browser has seen a trusted certificate on it, that browser won't let you click past a warning again, so going back to self-signed means clearing the site's HSTS entry.

## Help and feedback

- **Bugs and questions:** [open an issue](../../issues). Include the version (*Settings*, or `cat /etc/toolkit/version`), the page and what it shows.
- This is a community tool with no official support. For VCF or VMSP problems, open a case with Broadcom support.
- Blog: [virtualbytes.io](https://virtualbytes.io)

## Disclaimer

VMSP Toolkit is provided "as is", without warranty of any kind, express or implied. It is intended for **lab and proof-of-concept environments**. Virtual Bytes assumes no liability for any damage, outage or data loss arising from its use. Use on production systems is at your own risk.

## Licence

The appliance is distributed under the [MIT License](LICENSE). The DISA STIG text carried in the appliance's compliance pack is a US Government work and is not covered by that grant; the third-party software inside the appliance (Photon OS, Trivy, kubectl and others) ships under its own licences. Details in [NOTICE](NOTICE).

<sub>VMware, VMware Cloud Foundation, VCF, vSphere, vCenter, ESXi, NSX and SDDC Manager are trademarks of Broadcom. VMSP Toolkit is an independent project, not affiliated with, endorsed by or supported by Broadcom, VMware, DISA or the US Department of Defense.</sub>
