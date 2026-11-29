# Restricted UDM certificate delivery

Local implementation and isolated validation passed on 2026-11-27. The changes are raised as pull requests: NickJLange/udm-pro-configure#1 (restricted installer), NickJLange/private-smart-home-ansible#8 (controller wiring) and NickJLange/overlord#37 (this plan and the internal_cert_management documentation). New York and Wisconsin are bootstrapped and validated: setup, unchanged-certificate pushes, admin-key preservation, key-denial probes and TLS identity all verified against Vault fingerprints. Miyagi is not bootstrapped, `SUBDOMAINS_UDM_EXCLUDE` still skips every UDM site in the scheduled run, and no production certificate rotation, activation or service restart has been performed.

## Wisconsin bootstrap and push verified

The user requested Wisconsin bootstrap and certificate rotation. Wisconsin-only setup succeeded (ok=6 changed=4 failed=0); repeat setup reported changed=0. Exactly one restricted push authorization remains, unrelated keys are preserved, the original authorization backup matches the baseline, wrapper/configuration ownership and modes match the approved design, and fresh admin access works. The real lunarBeacon key is denied arbitrary `id` execution.

The actual container playbook read Vault and successfully delivered through the restricted key (ok=4 changed=0 unreachable=0 failed=0). Latest Wisconsin Vault version 70 already matches all four installed certificate/key files. The certificate expires January 2, 2027; live TLS validates system trust and hostname and matches its Vault leaf fingerprint. Before/after assertions verified unchanged certificate/backup content and inode/timestamps, UniFi PID 3732/start timestamps/restart count, boot ID and /usr 0775. No restart, reboot, fresh issuance or Vault write occurred. Fresh-certificate issuance/upload/push remains pending a decision if actual replacement rather than deployment of the current Vault certificate is required.

Evidence in mkrasberry `.amp/in/artifacts/udm-wi-*`: vault-and-target.log, bootstrap.log, bootstrap-repeat.log, push.log, before.json, after-bootstrap.json, after-push.json, auth-backup.log, key-denial.log, verification.log. Temporary staging/scripts/containers were removed; scheduled source/configuration/exclusions and New York remain unchanged.

## New York unchanged-certificate push verified

The user explicitly authorized running New York's push to verify the unchanged-certificate path. The actual playbook ran in lunarBeacon's existing controller image using its real dedicated SSH key, with temporarily mounted tested role/playbook source and verified SSH host key. Target list contained only New York. Vault read and valid-payload delivery succeeded: ok=4 changed=0 unreachable=0 failed=0, exit 0.

Before/after assertions confirmed identical certificate/key hashes, inodes, sizes, modes, mtime/ctime; existing backups; authorization and wrapper; UniFi PID/start/activation timestamps/restart count; device boot ID; /usr mode 0775; and trusted hostname-validated live TLS fingerprint. No certificate rewrite, restart or reboot occurred. Wisconsin was untouched. Temporary staging/scripts/containers were removed; deployed source and schedule/exclusions remain unchanged.

Evidence in mkrasberry `.amp/in/artifacts/`: `udm-ny-noop-targets.log`, `udm-ny-noop-push.log`, `udm-ny-noop-before.json`, `udm-ny-noop-after.json`, `udm-ny-noop-verification.log`. This verifies the real unchanged case, not a changed-certificate production rotation or deployment into the scheduled job.

## New York bootstrap results

The first preflight incorrectly required permission changes to `/usr`. The user rejected changing the appliance's existing OS permissions and explicitly approved removing the three-line executable-ancestor permission check, testing, then bootstrapping New York only. All installer/configuration/certificate/authorization path protections remain in place. The disposable integration reproduces `/usr` mode 0775, failed before the fix and passed afterward while asserting that mode stays unchanged. All 13 installer/setup and 8 controller tests passed again.

New York bootstrap completed: ok=6, changed=4, failed=0. Its repeat completed with changed=0. A fresh, non-multiplexed admin connection succeeded. The real lunarBeacon push identity authenticated with independently pinned host-key verification: `id` was denied, and `install-cert` with empty stdin reached the forced installer and rejected the payload without rotation. No private SSH key was copied off lunarBeacon.

Independent before/after assertions verified unchanged four certificate/key hashes, served TLS certificate, UniFi PID/active timestamp/restart count and root:root 0775 `/usr`. The installed root-owned wrapper matches the tested source, its directory/wrapper are 0700 and pinned hostname file is 0600. Exactly one restricted push authorization remains; all other authorization lines are unchanged, and the original authorization backup matches the baseline. The active authorization and backup are root:root 0600.

Evidence in mkrasberry `.amp/in/artifacts/`: `udm-vendor-permissions-red.log`, `udm-vendor-permissions-green.log`, `udm-ny-approved-bootstrap.log`, `udm-ny-bootstrap-repeat.log`, `udm-ny-key-probes.log`, `udm-ny-verification.log`, and `udm-ny-approved-before.json` / `udm-ny-approved-after.json`. lunarBeacon's deployed source/configuration was not changed. No full certificate push or UniFi restart was run. Wisconsin bootstrap and validation followed after New York was approved; see the Wisconsin section above.

## Goal and approval

The user selected architecture 1A and approved implementation: retain root for privileged UDM certificate installation, but restrict the container's SSH key to a single root-owned installer. Preserve the existing administrative SSH key. This records the approved design and its local validation.

The current renewal path must stop requiring unrestricted remote Ansible/Python execution, a UDM-specific virtualenv, or UDM connectivity to Vault. Local implementation and isolated validation come first. Device bootstrap, activation of UDM delivery, and production service restarts require separate approval.

## Behavior before this change

- `private-smart-home-ansible/playbooks/ubiquti-configure-certs.yml` gathers remote facts and fixes the remote interpreter to `/root/venv/bin/python3`.
- `roles/udm-pro-configure/tasks/install_certs.yml` reads Vault on the UDM, moves every matching certificate/key into backup, writes four files under `/data/unifi-core/config`, and always restarts `unifi-core`.
- Both inspected UDMs have root-owned certificate files, root-run `unifi-core`, system Python, OpenSSL, sudo, and flock. Wisconsin lacks the required virtualenv and cannot resolve the Vault hostname.
- `internal_cert_management/scripts/update_udm.sh` invokes that playbook, but production excludes every site. Miyagi has no corresponding UDM inventory entry.
- The UDM role is a nested Git repository. Its local origin is the user's fork, but the parent `.gitmodules` still names the upstream repository. Delivery must use the fork that will contain this change.

## Selected architecture

### Administrative bootstrap is separate from renewal

Use an explicit setup playbook through the user's existing administrative SSH identity, never through the restricted push key. Setup provisions a root-owned installer and root-owned hostname configuration beneath `/data/certpush`, then restricts the supplied push key:

`restrict,command="/data/certpush/install-cert" ssh-ed25519 ...`

Preserve all other authorized keys. Ensure exactly one authorization for the push key remains: an unrestricted duplicate would defeat the restriction. Reject choosing an administrative key as the push key. Validate ownership and permissions of the installer, configuration, and containing directories. Do not grant sudo or create another account.

`/data` is an inspected appliance path, not a claim of firmware persistence. Reboot and firmware-upgrade persistence remain separate operational checks.

### One fixed operation, not a command dispatcher

The client requests the literal operation `install-cert`. The forced installer rejects any other `SSH_ORIGINAL_COMMAND`, arguments, interactive sessions, SFTP/SCP requests, and arbitrary shell commands. It never evaluates that value.

Accept a size-bounded JSON object on stdin containing only `certificate` (PEM leaf plus intermediates) and `private_key` (unencrypted PEM). Do not accept filenames, service names, hostname overrides, trust roots, shell fragments, or a skip-validation flag. Never print or log private key material.

Use system Python's standard library and the device's OpenSSL/systemctl. No pip packages or Vault access on the device. Clear inherited environment for privileged subprocesses and use fixed executable paths verified during setup.

### Validate and stage before installation

Acquire an exclusive lock before modifying certificate state. Validate the complete payload, certificate/key pairing, current validity, hostname against the root-owned device configuration, and chain against device system trust. All checks complete before touching live files.

The installer owns exactly four destinations: `unifi-core.crt`, `unifi-core-direct.crt`, `unifi-core.key`, and `unifi-core-direct.key` in the fixed UniFi configuration directory. Reject unsafe destination types and symlinks instead of following them. Preserve the existing accepted root ownership and 0644 file mode policy in this change.

Compare all destinations; return `changed=false` without restart when already correct. For changes, stage replacements and preserve the previous four files before replacing any live file. Use same-filesystem per-file replacement; do not claim that replacing four files is globally atomic. On installation or restart/readiness failure, restore the prior file set and attempt to restore service availability, while returning a failure if rotation failed. Bound subprocess and readiness waits. Exit successfully only after the installed state and service readiness checks succeed. A short JSON response reports changed/unchanged without secrets.

Hard-kill/power-loss transaction recovery is not proven by exception rollback. Do not advertise uninterrupted rotation or automatic recovery from arbitrary device power loss.

### Controller-side Ansible

The renewal playbook must not gather facts or execute Ansible modules over the restricted SSH connection. Run Vault retrieval and the SSH client on the controller. Read the existing RSA Vault secrets with TLS validation enabled; send the JSON payload on SSH stdin with logging suppressed. Select root explicitly, use the mounted production private key and established SSH configuration, and request only `install-cert`. Propagate nonzero SSH/installer exits; derive Ansible changed status from the installer's response.

Keep the existing `update_udm.sh` orchestration and exclusion mechanism. Do not modify Linux delivery or silently enable excluded production sites. No arbitrary command execution fallback and no disabling certificate validation to accommodate the new path.

## Implementation sequence and files

1. **Restricted installer and bootstrap**
   - Create `roles/udm-pro-configure/files/install-cert` and behavior tests within the role.
   - Add role bootstrap tasks/configuration and `playbooks/udm-certpush-setup.yml` using the administrative identity.
   - Extend the role defaults/README with the protocol, setup procedure, accepted key restrictions, trust requirements, permissions, and rollback limits.
2. **Controller integration**
   - Replace the role's remote certificate-copy path with controller-side Vault read and one restricted SSH invocation.
   - Update `playbooks/ubiquti-configure-certs.yml` to remove remote fact gathering and the fixed virtualenv requirement.
   - Correct the parent's UDM role Git source to the existing user fork when preparing the deliverable. Preserve unrelated inventory and environment edits.
   - Document setup and renewal in `internal_cert_management/README.md`; adjust script entrypoint checks only if the implementation changes that contract.
3. **Verification and review**
   - Add failing contract tests before implementation and observe RED, then GREEN.
   - Run isolated integration tests with disposable SSH/Vault endpoints and a test CA, using the built container and real restricted key authorization.
   - Run existing role/Ansible and certificate-management tests and syntax checks. Review the security boundary independently before proposing production rollout.

## Verification cases

- A trusted, valid site certificate/key pair installs all four correct files and makes the service ready.
- A second identical payload leaves files unchanged and does not restart; a different valid pair rotates successfully and preserves a usable backup.
- Reject wrong hostname, untrusted/expired/not-yet-valid certificate, mismatched/encrypted key, malformed/oversized JSON, unknown fields, path-like fields, and unexpected SSH commands before live state changes.
- Shell, SFTP/SCP, PTY and forwarding attempts with the push key are denied; the separate administrative key still works.
- An existing unrestricted duplicate push-key authorization is removed during setup without removing the administrative key; provisioning is repeatable.
- Reject symlink/special-file destinations and concurrent installation attempts safely.
- A failed installation, restart or readiness check returns nonzero and restores previous files; report recovery failure distinctly.
- With Vault unreachable from the device and no device virtualenv/hvac, the controller still fetches the real secret and completes the restricted push. An authentication or Vault error must fail the job without secrets in output.
- Existing Linux delivery, excluded-site behavior, and aggregated failure propagation continue to work.

## Local verification results

- Controller image `localhost/cert-renewal-udm-test` built from the existing Containerfile with `podman build --build-arg LEGO_ARCH=arm64 -t localhost/cert-renewal-udm-test internal_cert_management/` on the arm64 build machine.
- All 13 installer/key-setup behavior tests passed. They exercise real OpenSSL, generated certificates, local TLS and filesystem changes; only the systemd boundary and specific failure injections are substituted.
- Real SSH plus TLS-enabled Vault integration passed using the actual controller Ansible playbooks. It checks repeatable admin setup, duplicate push-key removal from both authorization files, retained admin access, denied arbitrary commands/SFTP/PTY/forwarding, controller-only Vault reads without device hvac/virtualenv, four-file rotation, restart-free repeats, backup contents, restart-failure rollback and independently retrieved live TLS identity. Wrong-hostname Vault TLS and a missing secret each fail without changing device files. The harness exits 0 only after all assertions; those deliberate negative cases produce expected Ansible FAILED output.
- All 8 existing controller delivery tests passed, including UDM exclusions and aggregate failure propagation. The environment-loading/shell checks passed.
- Existing Linux SSH/Vault integration passed: administrative install, sudo-less certpush rotation, backup, repeat and controller-only Vault access.
- Both changed playbooks passed syntax checks in the controller image. Python parsing, shell syntax and tracked diff whitespace checks passed.

The independent security review identified partial-write rollback allocation, insufficient private-key consistency checking and systemd-only readiness. Reproducing tests first failed, then passed after staging all new/backup/rollback files before live writes, validating private parameters with OpenSSL, and requiring a trusted hostname-matching local TLS handshake with the exact expected certificate for install, repeat and recovery. A bootstrap parser regression for opaque SSH comments was also reproduced and fixed. Python 3.13 correctly rejected the original test CA without key usage; the test CA was corrected without relaxing validation.

Evidence is in the local validation artifact bundle (mkrasberry `.amp/in/artifacts/`): `udm-controller-build.log`, `udm-review-red.log`, `udm-installer-tests.log`, `udm-integration.log`, `udm-controller-regression.log`, and `udm-linux-regression.log`. No production inventory or credentials are used by the disposable tests.

The real UDM init/service lifecycle, system trust and loopback TLS binding still need a device trial. Firmware persistence and crash/power-loss behavior remain unproven. This local result does not establish that lunarBeacon's scheduled job or the production UDMs are fixed.

## Delivery boundary

The user authorized and received New York and Wisconsin wrapper/key bootstrap and validated both devices' unchanged-certificate pushes. No approval covers a production certificate rotation, UniFi restart, enabling excluded sites, merging, or deploying new source to lunarBeacon. Existing UDM exclusions remain unchanged until the pull requests merge and each remaining device is bootstrapped and validated.
