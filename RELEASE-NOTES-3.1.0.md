# VMSP Toolkit 3.1.0

The last time you redeploy to move up a version. From 3.1.0 on, a new
release is a signed file you upload, not an appliance you rebuild. This
release also lets you put your own CA-signed certificate on the appliance,
and it has been run against VCF 9.1.2.

**Download:** [v3.1.0 release](https://github.com/virtual-bytes/vmsp-toolkit/releases/tag/v3.1.0)
· SHA-256 `17d6ed74847ddaaa73066dab327fe6be054438a1da7624cee1d203e6509e23a2`

**Coming from 3.0.1 or 3.0.2?** Deploy 3.1.0 fresh and carry your settings
across with `vmsp-toolkit-export-3.0.py` (see [Moving from 3.0.x](#moving-from-30x)).

### Updates in place

*Settings › Update* takes an update bundle (`vmsp-toolkit-update-<version>.tar`,
published next to the OVA from the next release on). Before anything happens
it shows you the version it goes to, which key signed it, which tools and
Python packages change, whether saved state needs converting, and which
services restart.

When you apply it, the appliance:

- checks the Ed25519 signature and the SHA-256 of every file, and refuses a
  bundle built for a different version;
- copies its state aside and unpacks the new release next to the running
  one, never over it;
- switches over, restarts the web service and checks it is healthy;
- puts the previous release and state back by itself if that check fails.

The previous release is kept, so **Roll back** is on the same page. A bundle
can't touch networking, SSH keys or the certificate. The console does the
same with `toolkit verify-update`, `toolkit update` and `toolkit rollback`.
The appliance never looks for updates on its own.

### Settings export and import

*Settings › Export settings* writes your instances, settings and schedules,
risk acceptances, and pinned host keys and certificates into one `.tkx`
file, encrypted with a passphrase you choose (scrypt and AES-256-GCM). Scan
history and evidence are optional. Passwords, the VCF service account, saved
logins, the vulnerability database and the appliance's own SSH and TLS keys
never go in it. On import, the other appliance shows what is new, what it
already has, and lets you choose which side wins where they overlap.

### Your own certificate

*Settings › Appliance certificate* replaces the self-signed HTTPS
certificate:

- **Create a signing request** on the appliance. It fills in the hostname,
  short name and IP addresses, and the key never leaves the appliance.
  Paste back what your CA signs, with the intermediate if there is one.
- **Import** a certificate and key made elsewhere, as PEM or `.pfx`/`.p12`.
- **Make a new self-signed one**, or go back to the previous certificate.

A certificate that doesn't match its key, has expired, isn't for TLS
servers or has a weak RSA key is refused. Smaller problems, such as a name
it doesn't cover, are warnings you can confirm. After installing, the
appliance checks nginx is serving the new certificate and puts the old one
back if not. On the console, `toolkit cert previous` (or `c` in the menu)
undoes a change.

The first-boot self-signed certificate now also names the short hostname
and the appliance's IP addresses.

### VCF 9.1.2

- **Upgrade precheck.** 9.1.2 refuses the "General Upgrade Readiness"
  target. The precheck now takes its target from the newer releases SDDC
  Manager lists for the domain, and says there is nothing to precheck when
  there are none. 9.1.1 still tries "General Upgrade Readiness" first.
- **Old SoS results.** A green SoS result older than 7 days no longer
  counts as a pass. The readiness row and the SoS panel say how old it is.
- **kubectl 1.35.10.** The runtime in 9.1.2 runs Kubernetes 1.35.6.
- **Port 6443.** 9.1.2 can block outside access to the runtime's
  Kubernetes API. When kubectl gets no answer there, the web UI and the
  console menu name that setting as the likely cause.
- **Password expiry.** When SDDC Manager returns no expiry for a
  credential, the row says so instead of showing a bare "unknown".
- Broadcom calls VMSP "VCF services runtime" from 9.1.2. The toolkit keeps
  its name.

### Logins that survive a restart

A **Remember on this appliance** box next to Connect on the VCF
Infrastructure pages keeps the SSO, NSX and SDDC Manager logins in a
root-only file, so a restart or an update no longer clears them. It is off
by default and never exported. **Forget credentials** deletes the file, and
a login that VCF rejects is removed from it straight away, so a password
changed elsewhere can't run into SDDC Manager's 24-hour lockout. The
scheduled run uses the saved logins when there is no service account.

### The web UI, rebuilt underneath

- Scripts and styles load only from the appliance's own files, under a
  strict content security policy, so nothing that slips in from cluster or
  scanner data can run or restyle the page.
- Every value that reaches the page is escaped, and the build fails if one
  isn't.
- Status is shown by shape as well as colour, tables fit a phone, findings
  and hardening open on "needs attention", and every table has a loading,
  empty and failed state.
- A PackageDeployment that is still progressing shows as in progress, not
  failed.
- Worker rightsizing warns when the workers are below management.large:
  installing VCF Log Management or Real-time Metrics sizes them back up,
  which starts a worker rollout you didn't plan (KB 455842, issue #3).

### Security hardening

These come from a 3.0.2 that was built but never published:

- The deploy wizard requires a root password, and root SSH by password is
  on only once one is set.
- `govc` enforces the pinned vCenter certificate.
- The web service runs in a much tighter systemd sandbox.
- Image scans tunnel only the VMSP registry and verify TLS for every other
  registry.
- SSH offers hybrid post-quantum key exchange first (mlkem768x25519,
  sntrup761x25519).

### Moving from 3.0.x

3.0.x can't take update bundles, so deploy 3.1.0 as a new VM. The export
script only reads, so the old appliance stays as it was until you are
happy with the new one.

```bash
# on the 3.0.x appliance, as root
sha256sum -c vmsp-toolkit-export-3.0.py.sha256
python3 vmsp-toolkit-export-3.0.py        # add --with-history for scan history

# on the new 3.1.0 appliance: Settings › Import, or
toolkit import vmsp-toolkit-settings-<host>-<date>.tkx
```

Then log in to VCF again from the new appliance. The import screen lists
anything else it didn't bring.

### Requirements

vSphere 9 (ESXi 9.0 or later, virtual hardware 22), 2 vCPUs, 4 GB of
memory, 20 GB of disk. Tested against VCF 9.1.1 and 9.1.2.
