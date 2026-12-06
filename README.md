# Foreman configuration by Ansible
This role provides a means to provision a Foreman or Satellite server with an organization and some content

This role requires the following Ansible Collections in order to work:

* 'theforeman.foreman' 4.0.0 or higher
* 'ansible.utils' 5.0.0 or higher
* 'ansible.posix' 1.6.0 or higher
* 'containers.podman' (registry login during the containerized install)
* 'community.postgresql' (when using the Kea PostgreSQL backend)
* 'freeipa.ansible_freeipa' (when using IPA authentication)

Tested with Ansible 2.18 and higher

This role supports Foreman 5.0 / Katello 5.0 and up or Red Hat Satellite 6.20 and up. When installing a system, the role assumes the system has been configured with the correct repositories (for example with `thulium_drake.general.subsciption_manager`).

Other requirements on the Ansible controller:

* python-netaddr (for subnet related tasks)

Check out the [example inventory and playbooks](../playbooks) for some guidance! Or read my [blog post](https://theforeman.org/2020/10/foreman-config-as-code.html).

## Content Views (CV), Composite Content Views (COV) and publishing
When this role is used to create new content views and composites, the following strategy is applied:

* Content views are created with the same name as the product they contain
* Repositories that are newly created will be synchronized after creation (asynchronously)
* Composite content views that are newly created will be promoted to all lifecycle environments in the organization

The idea behind this is that COVs are the only things that are associated with clients. The Base CVs themselves are only present in the Library and should not be promoted to any other environment.

All created COVs have auto_publish enabled and sample playbooks to 'tag' a new version and publish it are provided.

## Installing Foreman or Satellite
`tasks/install.yml` is the single entry point for a containerized deployment and is split by server type:

* `install_prep_foreman.yml` — Foreman-only preparation: the `foreman-release` and `katello-repos` repositories from `foreman_repo_base_url`/`foreman_release_version`, package update, the `foremanctl` and `foreman-cli` packages, and no `--flavor` (upstream takes it from the deploy playbook)
* `install_prep_satellite.yml` — Satellite-only preparation: `satellite-cli` and `satellitectl` packages, the `registry.redhat.io` login and `--flavor satellite`
* `install_container.yml` — everything both share: the initial admin/organization/location options, the TLS certificate options, the `/etc/hosts` fixes and the `{{ foreman_deploy_cli }} deploy` run

`firewall.yml` holds every firewalld change and is included by both flows: the install flow opens the base ports (the `RH-Satellite-6` profile or `http`/`https` plus 8000/8443/9090), and a configuration run additionally opens the DHCP and TFTP ports when those features are enabled and the deployment provides them.

Both server types are installed with the same command, `foreman_server_type` selects the preparation:

```yaml
- hosts: 'foreman'
  tasks:
    - ansible.builtin.import_role:
        name: 'foreman'
        tasks_from: 'install.yml'
```

Separate Smart Proxies and Capsules are out of scope for now: the install tasks only cover the server, and the role's proxy related configuration applies to the server's own Smart Proxy record.

## Lab hacks
`tasks/hacks.yml` is not part of the role's normal task flow. It applies the containerized deployment features that are not in the installed release yet — DNS (foremanctl#532), HTTP Boot (foremanctl#518) and Kea DHCP (foremanctl#531) — by patching the installed package tree in place (`*.pre-augment` backups, `dnf reinstall foremanctl` restores it), and then verifies two things: that `foremanctl features` lists the new features, and whether the deployed Smart Proxy image ships `modules/dhcp_kea`. Without that provider the proxy disables the DHCP module ("following providers are not available ['dhcp_kea']") even though the feature is enabled.

```yaml
- hosts: 'foreman'
  tasks:
    - ansible.builtin.import_role:
        name: 'foreman'
        tasks_from: 'hacks.yml'
```

The hacks live in `tasks/hacks/`: `prepare.yml` (paths, backups), `hack_dns.yml`, `hack_httpboot.yml`, `hack_dhcp.yml`, `verify.yml`.

> **No warranty, and you keep both pieces.** These tasks rewrite files inside the installed deployment tree: they patch `$OBSAH_DATA` (`/usr/share/foremanctl/src`), back up what they touch as `*.pre-augment`, and can leave the deployment CLI, the Smart Proxy configuration or a running server in a state upstream does not test — including a state you cannot get back out of with `foremanctl deploy`. Run them on a host you are prepared to reinstall, snapshot the VM first, and never on anything carrying workloads. `dnf reinstall foremanctl` restores the patched files themselves, but nothing here restores the deployment state around them. If it eats your dog, breaks a provisioning chain mid-install or leaves a half-applied feature behind, that is on you, not on this role, its maintainers or the upstream projects whose pull requests these patches anticipate.

## Running parts of the role (tags)
Every task carries a tag, so a configuration run can be limited to one slice. `always` tasks (package facts, `/etc/hosts`, hammer credentials, input checks, organizations/locations/lifecycles) run with any selection.

| Tag | Covers |
|---|---|
| `content` | the whole content lifecycle: products and repositories, sync plan, HTTP proxy, sync timeout, download policies, the pulp Smart Proxy record, then CVs, COVs and activation keys |
| `cvs` | content views and composite content views only (needs the products to exist) |
| `activation_keys` | activation keys and host collections only (needs CVs to exist) |
| `deployment` | everything needed to deploy hosts: Kea DHCP, TFTP, PXE templates, HTTP Boot, DNS, domains/subnets, media/OS, host groups, hostname generator |
| `dhcp`, `tftp` | the Kea/TFTP server configuration only |
| `pxe`, `httpboot`, `dns`, `subnets`, `os`, `hostgroups` | the individual deployment pieces |
| `settings` | global Foreman settings outside the above |
| `auth` | external authentication source and external usergroups |
| `tls` | WebUI TLS certificate rollout |

```sh
--tags content                               # products -> CVs -> keys, the full content lifecycle
--tags cvs                                   # only CVs/COVs (products must already exist)
--tags activation_keys                       # only keys (CVs must already exist)
--tags deployment                            # Kea + TFTP + PXE + HTTP Boot + DNS + subnets + OS + host groups
--tags pxe,httpboot                          # boot configuration only
--tags dhcp                                  # Kea and the DHCP firewall ports
--tags tftp                                  # TFTP daemon, bootloader and its firewall port
--tags hostgroups                            # host groups only (needs subnets and OS)
--tags auth                                  # IPA/LDAP + external usergroups
```

Two things to keep in mind: tags filter, they do not order, so a narrow selection can reference objects a previous narrow run was supposed to create; and `firewall.yml` is included with `deployment`, `dhcp` and `tftp`, so any of those selections opens the ports the role manages (base ports included).

### Which tag to run after a change

| Changed | Run |
|---|---|
| `tasks/configure_dhcp.yml`, `templates/dhcp4.conf.j2`, DHCP defaults | `--tags dhcp` |
| `tasks/configure_tftp.yml`, TFTP and bootloader defaults | `--tags tftp` |
| `tasks/configure_pxe.yml` | `--tags pxe` |
| `tasks/configure_httpboot.yml` | `--tags httpboot` |
| `tasks/configure_dns.yml` | `--tags dns` |
| `tasks/domains_subnets.yml` | `--tags subnets` |
| `tasks/installmedia_os.yml` | `--tags os` |
| `tasks/host_groups.yml` | `--tags hostgroups` |
| `tasks/host_collections.yml` | any of `content`, `activation_keys`, `hostgroups`, `deployment` |
| `tasks/products.yml`, `tasks/products_redhat.yml`, `tasks/http_proxy.yml`, the sync and policy settings | `--tags content` |
| `tasks/cv_add_base.yml`, `tasks/cv_add_base_product.yml`, `tasks/comp_content_views.yml` | `--tags cvs` (or `content`) |
| `tasks/activation_keys.yml` | `--tags activation_keys` (or `content`) |
| `tasks/configure_custom_tls.yml` | `--tags tls` |
| `tasks/configure_authentication*.yml` | `--tags auth` |
| `tasks/firewall.yml` | `deployment`, `dhcp` or `tftp` — any of them opens the full port set |
| `tasks/organization_lifecycle.yml`, the prerequisites in `tasks/main.yml` | run with every selection (`always`) |
| `tasks/install.yml`, `tasks/install_prep_*.yml`, `tasks/install_container.yml` | install flow, no tags |
| `tasks/hacks.yml`, `tasks/hacks/` | `tasks_from: hacks.yml`, no tags |
| `README.md`, `.ansible-sign/` | nothing to run |

A few variables are consumed by more than one slice, so run the matching combination: `foreman_lifecycle` → `content,deployment`; `foreman_instance_deploy_interfaces` → `dhcp,tftp,subnets`; `foreman_default_pxe_loader` → `hostgroups`. Changes that alter what the container deployment itself provides (packages, image tags, feature lists) need a `foremanctl deploy` rather than a tagged configuration run.


## Limitations, bugs and workarounds
Sometimes the deployment is unable to succesfully complete the configuration of the Foreman services. The Ansible tasks have been configured to fail when the deployment wrapper signals an error (a non-zero `satellitectl`/`foremanctl` exit code, or a failed host in its Ansible play recap).

When an issue occurs, you can follow the following steps to localize the issue:

* Run ```satellitectl deploy``` (Satellite) or ```foremanctl deploy``` (Foreman) manually with the same options, or inspect the log it already wrote
* Check the logs in /var/log/foremanctl and with ```journalctl``` for the Quadlet services
* Restart the Foreman services, this will sometimes 'reset' things after which Foreman will succesfully wrap up the deployment.

For specific things, see below

### Information about Deployment and UEFI vs. BIOS
Testing has shown that various settings can have an effect on whether a host can boot from the network.

We have tested the following setups:

* OS Deployment:
  * KVM
    * BIOS: set `pxe_loader: 'PXELinux BIOS'` (boots over TFTP).
    * UEFI: works with the default `pxe_loader: 'Grub2 UEFI'` over TFTP; use `'Grub2 UEFI HTTP'` with `foreman_deploy_httpboot: true` for [HTTP Boot](#http-boot).

  * HyperV:
    * Gen1 (BIOS): works up to CentOS7 with `pxe_loader: 'PXELinux BIOS'`, CentOS8 and up requires Gen2.
    * Gen2 (UEFI): works with the default `pxe_loader: 'Grub2 UEFI'`; `'Grub2 UEFI HTTP'` with `foreman_deploy_httpboot: true` for HTTP Boot.

* Boot local
  * KVM
    * BIOS: works fine with `pxe_loader: 'PXELinux BIOS'`.
    * UEFI: works with the default `pxe_loader: 'Grub2 UEFI'`, or `'Grub2 UEFI HTTP'` when HTTP Boot is enabled.

  * HyperV:
    * Gen1: works fine.
    * Gen2: works fine, you must disable SecureBoot.

For BIOS-only fleets override `foreman_default_pxe_loader`, or set `pxe_loader` per OS in `foreman_operating_systems`.

Proxmox: UEFI network boot over `virtio` has been observed to fail at the loader fetch (the guest firmware's TFTP client gets no usable reply, `curl --tftp-no-options` from another host still works), while the same VM with an `e1000` NIC boots fine. Use `e1000` for VMs that PXE/HTTP boot; keep `virtio` for VMs that are installed and registered, where it does not matter.

## HTTP Boot
The role configures UEFI PXE over TFTP by default. UEFI HTTP Boot is opt-in via `foreman_deploy_httpboot: true` (plus `pxe_loader: 'Grub2 UEFI HTTP'` on the OS/host group): the firmware then retrieves the boot loader over HTTP instead of TFTP. Host discovery and iPXE are not configured by this role.

What the role sets up:

* `pxe_loader: 'Grub2 UEFI'` on each host group (`foreman_default_pxe_loader`, overridable per OS with `foreman_operating_systems[].pxe_loader`); `Grub2 UEFI HTTP` is the alternative when HTTP Boot is enabled
* the `PXEGrub2` and `PXELinux` global default templates and the corresponding `global_PXEGrub2` / `global_PXELinux` settings
* `httpboot_proxy`, `tftp_proxy` and `template_proxy` on each subnet, only when the Smart Proxy advertises the matching feature
* `default_pxe_item_global: 'local'`, so unknown hosts fall back to local boot

The DHCP and TFTP servers are provided by this role (see the sections below), so the boot chain is complete except for these two pieces:

* The DHCP reservation carries the boot URL in the boot file option (option 67), for example `http://<smart proxy>:8000/httpboot/grub2/grubx64.efi`. The role's Kea setup is the DHCP server; when the deployment provides the `dhcp` feature the Smart Proxy writes that reservation, with the URL rendered from the host's PXE loader. On a deployment without the `dhcp_kea` provider Kea itself hands out that option 67 from the subnet and client-class configuration the role renders, so no reservation is needed.
* The Smart Proxy has to serve `/httpboot` on port 8000. Note that the `tftp` feature already mounts the TFTP root at that path, so the `httpboot` feature must not mount it a second time — podman rejects two mounts for the same destination with `duplicate mount destination`. The role removes a stale `httpboot-volume.conf` drop-in before deploying, and the hack patches the feature task to skip its own mount when `tftp` is enabled. `foreman_deploy_httpboot` enables the `httpboot` deployment feature (foremanctl#518, unmerged), which mounts the TFTP root into the proxy and renders `settings.d/httpboot.yml`. The role then checks and reports the rest: a `:http_port:` in the proxy's `settings.yml` (the feature derives its URL from that listener, so without it UEFI clients get nothing on 8000) and `grub2/grubx64.efi` in the TFTP root (copy it from `grub2-efi-x64`, or provide the signed shim and use `Grub2 UEFI HTTPS SecureBoot`). On a deployment without the feature the role warns and changes nothing. HTTPBoot serves the same files as TFTP, so the TFTP feature is still required even when no TFTP daemon is used for booting; `templates` and `tftp` are available as deployment features from foremanctl 3.4.

## DHCP (Kea)
`foreman_deploy_dhcp: true` makes this role maintain a **Kea** DHCPv4 server and gives the Smart Proxy the `dhcp_kea` provider, so Foreman owns the host reservations while this role owns the static configuration. Kea is the only DHCP server this role supports: ISC DHCP is end-of-life and no longer ships with EL10, and there is no provider selection.

The Kea side is rendered by the role from `foreman_deploy_networks` into `/etc/kea/kea-dhcp4.conf` on `foreman_deploy_dhcp_host`:

* one `subnet4` per network with the first pool from `dhcp_range_start`/`dhcp_range_end` (falling back to `range_start`/`range_end`) and the `routers`, `domain-name` and `domain-name-servers` options
* the HTTP control socket (`foreman_deploy_dhcp_api_address`/`_port`, HTTP basic auth) and the `lease-database` / `hosts-database` (PostgreSQL by default, memfile supported), plus the `libdhcp_host_cmds.so` and `libdhcp_lease_cmds.so` hooks that let the Smart Proxy manage reservations. `multi-threading` is disabled: the SQL backends reclaim expired leases with an optimistic `UPDATE... WHERE address = … AND expire = …`, which packet threads on other cores make miss during a reclaim sweep and leave the lease permanently unreclaimable (`ALLOC_ENGINE_V4_LEASE_RECLAMATION_FAILED`, no DHCPACK for the client asking for it)
* the `dhcp` firewalld service (67/udp, once `foreman_instance_deploy_interfaces` is set) and the API port. The API address, the Kea listen interfaces and the TFTP `servername` all derive from `foreman_instance_deploy_interfaces`; an empty list leaves Kea in API-only mode
* `kea`, `kea-hooks` and, for the PostgreSQL backend, `python3-psycopg2`. When `foreman_deploy_dhcp_db_admin_password` is empty the admin password is read from the `postgresql-admin-password` podman secret that the containerized deployment already mounts into the PostgreSQL container
* a `kea-dhcp4` drop-in that waits for the database port before the service starts (`foreman_deploy_dhcp_db_start_timeout`, default 300 s) and restarts it with `Restart=on-failure`/`RestartSec` (`foreman_deploy_dhcp_db_restart_delay`). Kea opens its databases at startup and exits when the first connection fails, while the deployment's PostgreSQL starts inside the Foreman pod and is often not reachable yet; the same variables as the `max-reconnect-tries`/`reconnect-wait-time` of both databases (`foreman_deploy_dhcp_db_max_reconnect_tries`, `foreman_deploy_dhcp_db_reconnect_wait_time`) cover a connection lost later. The drop-in also sets `TZ=UTC`: the PostgreSQL backend renders lease timestamps with `localtime_r()` and sends naive strings that the server parses in its session time zone, so Kea and the database have to use the same zone. With a non-UTC host time zone the stored `expire` is offset, the `WHERE address = … AND expire = …` of every UPDATE shifts it again and no existing lease can be rewritten — reclamation fails with `ALLOC_ENGINE_V4_LEASE_RECLAMATION_FAILED` and renewals break. The role asserts that the database session's offset is zero now and in half a year (so `UTC`, `Etc/UTC` and friends pass, `CET` and other fixed-offset zones do not, regardless of the name).

The Smart Proxy side is a deployment feature, not something the role writes by hand:

```sh
foremanctl deploy --add-feature dhcp \
  --foreman-proxy-dhcp-kea-url http://kea.example.com:8000/ \
  --foreman-proxy-dhcp-kea-username kea --foreman-proxy-dhcp-kea-password … \
  --foreman-proxy-dhcp-kea-verify-ssl false --foreman-proxy-dhcp-kea-http-timeout 5
```

The role derives those arguments from `foreman_deploy_dhcp_proxy_url`, `foreman_deploy_dhcp_api_user`, `foreman_deploy_dhcp_api_password`, `foreman_deploy_dhcp_verify_ssl` and `foreman_deploy_dhcp_http_timeout`, and adds `--flavor satellite` when `foreman_server_type` is `satellite`. The deployment renders `settings.d/dhcp.yml` (enables the module, provider fixed to `dhcp_kea`) and `settings.d/dhcp_kea.yml` (API URL and credentials) into the proxy container and restarts it.

What that requires, and what happens without it:

* the `dhcp` deployment feature (foremanctl#531) and the `dhcp_kea` provider in the proxy (smart-proxy 5.1, merged 2026-11-23). The role probes `foreman_deploy_cli features` first and prints a warning instead of failing when the feature is missing
* Kea is installed and configured **regardless** of that: the daemon, subnets, pools, leases and boot options are the role's job. Only the proxy wiring (reservations through `dhcp_kea`) depends on the feature and the provider
* a proxy without the provider disables the whole module and logs `Disabling all modules in the group ['dhcp']: following providers are not available ['dhcp_kea']`. The role detects that, skips only the feature deploy and tells you; the subnet keeps **Internal DB** IPAM, so Foreman assigns addresses from `range_start`/`range_end` itself
* the subnets follow the proxy's features: `dhcp_proxy`, `dns_proxy`, `tftp_proxy`, `httpboot_proxy` and `template_proxy` are only set when the proxy advertises them; without DHCP the role keeps `ipam: Internal DB` and `boot_mode: Static`
* the API port defaults to 18000, leaving 8000 to the Smart Proxy's HTTP listener (`templates`, `httpboot`)
* provider limitations: Kea 3.0 or newer, global reservations unsupported, only the first pool of each subnet is used

When the proxy cannot provide DHCP (no `dhcp_kea` provider in the image, e.g. the released 5.1 stream), Kea still bootstraps the clients on its own: each subnet gets `next-server` (the TFTP servername, default the deploy address) and `boot-file-name` (`grub2/grubx64.efi`, the loader `configure_tftp` publishes), and an `HTTPBoot` client class matching `HTTPClient` in option 60 receives the same file as `http://<next-server>:8000/httpboot/grub2/grubx64.efi` when `foreman_deploy_httpboot` is on. Both are also published as DHCP option 67 (`boot-file-name`), because EDK2's HTTP Boot client reads the URI from that option and ignores the BOOTP `file` field. There is nothing to configure for this — it is derived from the deployment. The config is `authoritative`, so a client that asks for an address Kea did not offer gets a NAK instead of silence.

## TFTP
`foreman_deploy_tftp: true` installs a TFTP server on `foreman_deploy_tftp_host` and enables the deployment's `tftp` feature, so Foreman can write the per-host boot files (`grub.cfg-<mac>`, `pxelinux.cfg/01-<mac>`) that clients fetch.

The role maintains the daemon, which the containerized deployment deliberately leaves alone:

* the `tftp-server` package and the socket-activated `tftp.socket`
* the TFTP root (`foreman_deploy_tftp_root`, default `/var/lib/tftpboot`); an empty directory is created, and an `ExecStart` override re-jails `in.tftpd` if you point it elsewhere
* the `tftp` firewalld service (69/udp)
* the TFTP `servername`, taken from the first of `foreman_instance_deploy_interfaces` (fallback: the default IPv4 address), so DHCP and TFTP advertise the address on the provisioning network

The proxy side is a deployment feature (foremanctl#975, foremanctl >= 3.4):

```sh
foremanctl deploy --add-feature tftp \
  --tftp-root /var/lib/tftpboot --tftp-servername <provisioning address>
```

It chowns the root to the Smart Proxy container user, labels it `public_content_rw_t`, keeps that ownership across tmpfiles runs, mounts the root into the proxy container and renders `settings.d/tftp.yml`. The role no longer touches any of that: the old secret/drop-in approach is gone. It probes the feature first: when the installed CLI does not provide it, the role installs and changes nothing and prints a warning, because without the feature the proxy could not write into the root anyway.

The daemon stays read-only: the Smart Proxy writes the files, `in.tftpd` only serves them, which is why `tftp-server`'s default `--permissive --read-only` unit is left alone. The role installs `foreman_deploy_tftp_bootloader_package` (`grub2-efi-x64`) and publishes `grubx64.efi` into `grub2/` in the TFTP root, so UEFI PXE and HTTP Boot have a loader to fetch; for Secure Boot use the signed shim and `Grub2 UEFI HTTPS SecureBoot` instead.

## DNS
`foreman_deploy_dns: true` enables the Smart Proxy's `dns` feature with the `nsupdate` provider, so Foreman creates A and PTR records in an existing BIND server over RFC 2136. The role does not run a DNS server and opens no port for it: `nsupdate` is outbound to the DNS server on 53.

```sh
foremanctl deploy --add-feature dns \
  --dns-provider nsupdate \
  --dns-nsupdate-keyfile /etc/rndc.key \
  --dns-server <bind server>
```

What it needs:

* an RNDC key placed on the system (`foreman_deploy_dns_keyfile`, default `/etc/rndc.key`); the role only checks that it exists and is readable, the deployment turns it into a podman secret and mounts it into the proxy as `/etc/foreman-proxy/rndc.key`
* the hostname of the server that accepts the updates (`foreman_deploy_dns_server`, default the Foreman host). It has to be the **authoritative** server for the zones, not the recursor the networks hand out: a recursor is authoritative for nothing, answers unsigned, and `nsupdate` reports that as `expected a TSIG or SIG(0)`.
* a foremanctl with the `dns` feature, which is currently **foremanctl#532 and unmerged**, so a released deployment has no `dns` entry in `foremanctl features`. The role probes it first and, when it is absent, installs and changes nothing and prints a warning. The record TTL is foremanctl's default (86400 s); there is no CLI flag for it yet.

### Bug: Error creating OSes
Remove all the OSes from Hosts -> Operating systems (you can't delete the one where the foreman server is in)

### Limitation: Resources with passwords always change
Because the Foreman modules can't see the current password set for password fields, these cannot be compared.

Therefore these always changes (Operating systems, Upstream repo credentials etc.). This can cause extra actions
depending on the resource changed. This hasn't proven problematic so far, but the play execution can take a
little longer because of it.

### Limitation: Host groups always use the first partition table in the list
As the Host Groups are the combined result of Activation Keys, Operating Systems and Lifecycles, the amount of
configurability is limited. At time of writing the role will configure all hostgroups with the same Partition Table.

An example for a deployment with a different Partition Table is shown below:

```
# The partition table below is set to ignore
# all disks except the first one for automatic partitioning.
# Please note that it is does not autodetect disk types (vd or sd)
# so you'll have to hardcode the disk to be used
foreman_partition_tables:
  - name: 'Kickstart default first disk only'
    os_family: 'Redhat'
    layout: |
      <%#
      kind: ptable
      name: Kickstart default first disk only
      model: Ptable
      description: Managed by Ansible, your changes will be lost
      %>
      zerombr
      clearpart --all --initlabel
      ignoredisk --use-only=sda
      autopart <%= host_param('autopart_options') %>

foreman_operating_systems:
  - name: 'CentOS'
    major_version: 7
    arch:
     - 'x86_64'
    os_family: 'Redhat'
    kickstart: true
    kickstart_repo: 'CentOS7-Base'
    partitions:
      - 'Kickstart default first disk only'
    root_pass: 'some_password'
    parameters:
      - name: 'autopart_options'
        value: '--nohome'
```
