# Foreman configuration by Ansible

Configures a **containerized** Foreman/Katello or Red Hat Satellite deployment: organization, locations and lifecycle environments, products and content views, activation keys, host deployment (Kea DHCP, TFTP, DNS updates, PXE and HTTP Boot), external authentication and the WebUI certificate. Foreman/Katello 5.0 and up, Satellite 6.20 and up.

Installation and configuration are separate entry points: `install.yml` deploys the containerized server, the role's default tasks configure it afterwards. Both drive `foremanctl` (Foreman) or `satellitectl` (Satellite) through `foreman_deploy_cli`.

Required collections:
  * `theforeman.foreman`
  * `ansible.utils`
  * `ansible.posix`
  * `containers.podman`
  * `community.postgresql` (Kea PostgreSQL backend)
  * `freeipa.ansible_freeipa` (IPA authentication)

The controller needs `python-netaddr`. Tested with ansible-core 2.18 and higher. Satellite repositories are expected to be configured already, for example with `thulium_drake.general.subscription_manager`. Only Foreman repositories are configured by this role.

## Quick start

Install the server first; `foreman_server_type` selects the preparation:

```yaml
- hosts: 'foreman'
  roles:
    - role: 'thulium_drake.general.foreman'
      tasks_from: 'install.yml'
```

Then configure it. The defaults are an upstream Foreman with an example organization; a real deployment overrides the access data, one network and its content:

```yaml
- hosts: 'foreman'
  roles:
    - role: 'thulium_drake.general.foreman'
  vars:
    foreman_url: 'https://foreman.example.com'
    foreman_admin_password: '{{ vault_foreman_admin_password }}'
    foreman_organization: 'Example-Org'
    foreman_locations:
      - 'DC1'

    foreman_instance_deploy_interfaces:
      - 'ens192'

    foreman_deploy_networks:
      - name: 'Management'
        address: '10.0.0.0/24'
        range_start: '10.0.0.50'
        range_end: '10.0.0.149'
        network_gateway: '10.0.0.1'
        dns_primary: '10.0.1.10'
        dns_zone: 'lab.example.com'
        smart_proxy: 'foreman.example.com'
        boot_mode: 'Static'

    foreman_deploy_root_pass: '{{ vault_root_password }}'
    foreman_deploy_dhcp_api_password: '{{ vault_kea_api_password }}'
    foreman_deploy_dhcp_db_password: '{{ vault_kea_db_password }}'

    foreman_products:
      - name: 'Rocky9'
        type: 'yum'
        repositories:
          - name: 'BaseOS'
            url: 'https://dl.rockylinux.org/pub/rocky/9/BaseOS/x86_64/os'

    foreman_composite_content_views:
      - name: 'Rocky9-Base'
        components:
          - content_view: 'Rocky9'
            latest: true
```

## Tags

Every task carries a tag, so a configuration run can be limited to one slice:

| Tag | Configures |
|---|---|
| `content` | the whole content lifecycle: products and repositories, sync plan, HTTP proxy, sync timeout, download policies, the pulp Smart Proxy record, content views, composite content views and activation keys |
| `cvs` | content views and composites only (products must exist) |
| `activation_keys` | activation keys and host collections only (content views must exist) |
| `deployment` | everything needed to deploy hosts: Kea, TFTP, PXE, HTTP Boot, DNS, domains and subnets, media and operating systems, host groups |
| `dhcp`, `tftp` | the Kea or TFTP server and its firewall ports |
| `pxe`, `httpboot`, `dns`, `subnets`, `os`, `hostgroups` | the individual deployment pieces |
| `settings` | global Foreman settings outside the above |
| `auth` | external authentication source and external usergroups |
| `tls` | WebUI TLS certificate rollout |

Rules that are not obvious from the table:

* `firewall.yml` is included with `deployment`, `dhcp` and `tftp`, and always opens the full set of ports the role manages, base ports included.
* A few variables are consumed by more than one slice: `foreman_lifecycle` by `content` and `deployment`, `foreman_instance_deploy_interfaces` by `dhcp`, `tftp` and `subnets`, `foreman_default_pxe_loader` by `hostgroups`.

## Installing

`tasks/install.yml` is the single entry point for the containerized deployment and splits by server type:

* `install_prep_foreman.yml` — the `foreman-release` and `katello-repos` repositories from `foreman_repo_base_url`/`foreman_release_version`, a package update, `foremanctl` and `foreman-cli`
* `install_prep_satellite.yml` — `satellite-cli` and `satellitectl`, the `registry.redhat.io` login, and `--flavor satellite`
* `install_container.yml` — shared: the initial admin, organization and location options, the TLS options, the `/etc/hosts` fixups and the deploy run

`tasks/firewall.yml` holds every firewalld change and is included by both flows: the install opens the base ports (the `RH-Satellite-6` profile, or `http`/`https` plus 8000/8443/9090), and a configuration run additionally opens the DHCP and TFTP ports when those features are enabled and available.

Separate Smart Proxies and Capsules are out of scope: the install tasks cover the server only, and the proxy-related configuration applies to that server's own Smart Proxy record.

## Provisioning hosts

### Subnets, domains and IP addressing

`foreman_deploy_networks` renders the domains and subnets, and the same entries configure Kea. Subnet and domain proxy associations are **feature gated**: a proxy that does not advertise DHCP, DNS, TFTP or HTTP Boot is not associated, because Foreman rejects a subnet pointing at a proxy without the matching feature.

A containerized deployment without the `dhcp_kea` provider cannot manage reservations, so the subnets stay on Foreman's own addressing: `ipam: Internal DB` with `from_ip`/`to_ip` from `range_start`/`range_end`, and `boot_mode: Static`. Kea still hands out leases for PXE, so its pool has to be disjoint from what Foreman assigns:

```yaml
foreman_deploy_networks:
  - name: 'Management'
    address: '10.0.0.0/24'
    range_start: '10.0.0.50'       # Foreman assigns these
    range_end: '10.0.0.149'
    dhcp_range_start: '10.0.0.150' # Kea leases these
    dhcp_range_end: '10.0.0.200'
```

Without `dhcp_range_*` both use `range_start`/`range_end` and the role warns, because a dynamic lease can otherwise take an address Foreman already assigned.

### PXE and HTTP Boot

The role sets `pxe_loader` on every host group from `foreman_default_pxe_loader` (overridable per OS with `foreman_operating_systems[].pxe_loader`), installs the `PXEGrub2` and `PXELinux` global default templates and the matching `global_PXEGrub2`/`global_PXELinux` settings, and sets `default_pxe_item_global: 'local'` so unknown hosts fall back to local boot.

UEFI PXE over TFTP needs no additional feature; that is what `Grub2 UEFI` uses. HTTP Boot is opt-in with `foreman_deploy_httpboot: true` plus a `Grub2 UEFI HTTP` loader: the firmware then fetches the loader over HTTP. It needs the `httpboot` deployment feature (foremanctl#518, unmerged), a `:http_port:` in the proxy's `settings.yml` (the feature derives its URL from that listener), and the loader in the TFTP root. The `tftp` feature already mounts the TFTP root at `/httpboot`, so the `httpboot` feature must not mount it a second time — podman rejects duplicate destinations. The role removes a stale `httpboot-volume.conf` drop-in before deploying, and the hack patches the feature task to skip its own mount. Without the feature the role warns and changes nothing.

Verified boot paths:

| Platform | Firmware | `pxe_loader` | Notes |
|---|---|---|---|
| Proxmox VE | UEFI | `Grub2 UEFI HTTP` with `foreman_deploy_httpboot: true` | works with `e1000` NICs on the default `i440fx` machine type, or with `virtio` NICs on `q35` |
| Proxmox VE | BIOS | `PXELinux BIOS` | Kernel comes over TFTP instead of HTTP (might be a bit slower and tricky across firewalls) |

HyperV was not tested in this configuration. Host Discovery, iPXE and/or Secure Boot is not supported in this role.

### TFTP

The role maintains the daemon on `foreman_deploy_tftp_host`: the `tftp-server` package and its socket, the TFTP root, an `ExecStart` override when the root is not `/var/lib/tftpboot`, the `tftp` firewalld service, the `servername` that DHCP and TFTP advertise, and both loaders published into the root: grub under `grub2/` for UEFI, `pxelinux.0` plus the modules its menu needs for BIOS.

The proxy side is the `tftp` deployment feature (foremanctl#975, foremanctl >= 3.4). It owns the root: it chowns it to the container user, labels it `public_content_rw_t`, keeps that ownership across tmpfiles runs, mounts it into the proxy and renders `settings.d/tftp.yml`. The role probes the feature first and changes nothing when it is missing, because the proxy could not write into the root anyway.

The daemon stays read-only — the proxy writes the files and `in.tftpd` only serves them — which is why `tftp-server`'s default `--permissive --read-only` unit is left alone.

### DHCP (Kea)

Kea is the only DHCP server this role supports: ISC DHCP is end-of-life and no longer ships with EL10, and there is no provider selection.

The role renders `/etc/kea/kea-dhcp4.conf` on `foreman_deploy_dhcp_host` from `foreman_deploy_networks`: one `subnet4` per network with the first pool and the `routers`, `domain-name` and `domain-name-servers` options, an HTTP control socket, the `lease-database`/`hosts-database` and the `host_cmds`/`lease_cmds` hooks that let the Smart Proxy manage reservations. The boot chain is derived rather than configurable: `next-server` is the TFTP servername and the boot file comes from the loaders the TFTP slice publishes, chosen per client by architecture — a UEFI client (option 93 arch 6/7/9) receives grub, everyone else receives pxelinux (`PXELinux BIOS` in Foreman terms). The boot file is also sent as option 67 because EDK2's HTTP Boot client reads the URI from there and ignores the BOOTP `file` field; that option has to be set in the classes, since Kea gives subnet `option-data` precedence over client classes (host reservation > pool > subnet > shared network > class > global) while the BOOTP `file` field goes the other way round. A client asking for an address Kea did not offer gets a NAK, not silence.

Kea opens both databases while it starts and exits when the first connection fails, so a `kea-dhcp4` drop-in waits for the PostgreSQL port (`foreman_deploy_dhcp_db_start_timeout`) and restarts the unit on failure. The same drop-in sets `TZ=UTC`: the PostgreSQL backend renders lease timestamps with `localtime_r()` and sends naive strings that the server parses in its session time zone. With a host time zone that differs from the database's, every stored `expire` is offset, the `WHERE expire = …` of each lease UPDATE misses, and reclamation as well as renewals fail with `ALLOC_ENGINE_V4_LEASE_RECLAMATION_FAILED`. The role asserts that the database session offset is zero now and in half a year.

The proxy wiring is the `dhcp` deployment feature (foremanctl#531) with the `dhcp_kea` provider (smart-proxy >= 5.1). The role derives the feature arguments from the deployment, probes `features` and the provider before using them, and warns instead of failing. Kea itself is installed and configured regardless — only the reservations depend on the feature and the provider. A proxy without the provider disables the whole DHCP module (`following providers are not available ['dhcp_kea']`), which leaves the subnets on Internal DB addressing as described above.

Provider limits: Kea 3.0 or newer, no global reservations, and only the first pool of each subnet is used.

### DNS

The Smart Proxy pushes A and PTR records over RFC 2136 with the `nsupdate` provider, authenticated by an RNDC key that is already on the system. The role does not run a DNS server and opens no port for it; updates are outbound.

The feature is foremanctl#532, unmerged; the role probes it, warns and changes nothing when it is absent. The record TTL is the deployment's default (86400 s), there is no CLI flag for it yet.

## Content views, composites and activation keys

* Content views are created with the same name as the product they contain.
* Newly created repositories are synchronized after creation, asynchronously.
* Newly created composite content views are promoted to every lifecycle environment in the organization.
* All created composites have auto-publish enabled; a playbook that tags a new version and publishes it is in `playbooks/`.

Only the composites are associated with clients. The base content views stay in Library and are not promoted.

## Authentication and TLS

`foreman_authentication_type` selects the external source: `none`, `ldap`, `ipa` or `ipa_with_api`. `ipa` authenticates the WebUI only; `ipa_with_api` also accepts Kerberos tickets or PAM credentials on the API, and therefore for Hammer. External usergroups are configured from `foreman_external_admin_group`, `foreman_admin_group`, `foreman_admin_group_superuser` and `foreman_admin_group_roles`.

`foreman_custom_webui_cert`, `foreman_custom_webui_key` and `foreman_custom_webui_ca_bundle` roll out a custom WebUI certificate. Katello keeps using its own internal CA for the client mTLS certificates; this changes the WebUI certificate only.

## Unsupported hacks (but upcoming upstream features)

`tasks/hacks.yml` is not part of the normal task flow. It applies the deployment features that are not in the installed release yet, by patching the installed foremanctl tree in place, and then verifies what landed — that `foremanctl features` lists the new features, and whether the proxy image ships the required gems:

  * DNS (foremanctl#532)
  * HTTP Boot (foremanctl#518)
  * TFTP (foremanctl#975), only on foremanctl < 3.4: it is merged, and 3.4.0 already mounts the TFTP root itself, so applying the hack there would duplicate the mount
  * Kea DHCP (foremanctl#531), also depends on `dhcp_kea` gems in the `foreman-proxy` image

```yaml
- hosts: 'foreman'
  roles:
    - role: 'thulium_drake.general.foreman'
      tasks_from: 'hacks.yml'
```

Once a release ships those pull requests the hacks are not just unnecessary but harmful: they copy the files from the pull-request commits over what the build installed, downgrading them if the build is newer.

> **No warranty, and you keep both pieces.** These tasks rewrite files inside the installed deployment tree: they patch `$OBSAH_DATA` (`/usr/share/foremanctl/src`), back up what they touch as `*.pre-augment`, and can leave the CLI, the proxy configuration or a running server in a state upstream does not test — including a state `foremanctl deploy` cannot undo. Run them on a host you are prepared to reinstall, snapshot the VM first, and never on anything carrying workloads. `dnf reinstall foremanctl` restores the patched files, but nothing here restores the deployment state around them.

## Known issues

* **Password fields always change.** The Foreman modules cannot read a password back, so resources with one (operating systems, upstream repository credentials) are reported as changed on every run and may trigger follow-up actions.
* **Host groups share one partition table.** Host groups are the combined result of activation keys, operating systems and lifecycles, so all of them get the first partition table from `foreman_partition_tables`. Set the table and its options on the OS instead:
  ```yaml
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
        ignoredisk --only-use=sda
  ```
* **Operating system deletion.** Every OS has to be removed through *Hosts → Operating systems* before the role can recreate them.
* **Released proxy images have no `dhcp_kea`.** The provider exists from smart-proxy 5.2 on; on older images the DHCP feature cannot be enabled and the subnets stay on Internal DB addressing.
* **Deployment failures.** The role fails when the wrapper reports an error (non-zero exit, or a failed host in its play recap). To localise it, run `foremanctl deploy`/`satellitectl deploy` manually with the same options, read `/var/log/foremanctl` and the Quadlet units in the journal, and restart the services — a restart sometimes lets the deployment finish.

## Variables

### Access and deployment

| Variable | Default | Description |
|---|---|---|
| `foreman_admin_user` | `admin` | Foreman administrator used for every API call |
| `foreman_admin_password` | `secret` | Password of that administrator |
| `foreman_url` | `https://foreman.example.com` | URL Hammer and the API modules talk to |
| `foreman_validate_certs` | `false` | TLS verification for those calls |
| `foreman_server_type` | `foreman` | `foreman` or `satellite`; selects the install preparation and adds `--flavor satellite` |
| `foreman_deploy_cli` | `/usr/bin/foremanctl` | Deployment CLI; `satellitectl` is a symlink to it |
| `foreman_debug` | `false` | Log the arguments of tasks that carry secrets |

### Installation

| Variable | Default | Description |
|---|---|---|
| `foreman_repo_base_url` | `https://yum.theforeman.org` | Upstream repository base, used for `foreman` only |
| `foreman_release_version` | `5.0` | Foreman/Katello release series to install |
| `foreman_custom_webui_cert` | `''` | Custom WebUI certificate; empty leaves the deployment default |
| `foreman_custom_webui_key` | `''` | Key for that certificate |
| `foreman_custom_webui_ca_bundle` | `''` | CA bundle for that certificate |

### Organization and lifecycle

| Variable | Default | Description |
|---|---|---|
| `foreman_organization` | `Example-Org` | Organization everything is created in |
| `foreman_locations` | `['Example Location', 'Cloud/Other Location']` | Locations; nested names are supported |
| `foreman_lifecycle` | `['Library', 'Development', 'QA', 'Production']` | Lifecycle path; `Library` must be first |
| `foreman_infrastructure_lifecycle` | `['Library', 'Infra']` | Lifecycle path for infrastructure hosts |
| `foreman_download_policy` | `immediate` | Default download policy for repositories |
| `foreman_smartproxy_download_policy` | `on_demand` | Download policy for the pulp Smart Proxy |
| `foreman_mirroring_policy` | `mirror_content_only` | Mirroring policy for repositories |
| `foreman_daily_sync_time` | `00:00:00` | Time of the daily sync plan |
| `foreman_sync_timeout` | `300` | Connection timeout for syncs, in seconds |
| `foreman_run_content_sync` | `true` | Sync during a normal run; disable for configuration runs, since `download_concurrency` breaks idempotency |
| `foreman_publish_pause` | `5` | Minutes to wait after publishing a content view before promoting composites |
| `foreman_host_collections_lifecycle` | see `defaults/main.yml` | Host collections to create, one per lifecycle environment |

### HTTP proxy

| Variable | Default | Description |
|---|---|---|
| `foreman_http_proxy_policy` | `none` | `none` or `global_default_http_proxy` |
| `foreman_http_proxy_url` | `''` | Proxy URL, for example `http://proxy.example.com:3128` |
| `foreman_http_proxy_exceptions` | `['*.example.com']` | Hosts that bypass the proxy |

### Content

| Variable | Default | Description |
|---|---|---|
| `foreman_configure_redhat_repos` | `false` | Configure Red Hat subscriptions and repositories |
| `foreman_rh_subscription_manifest` | `files/path/to/manifest.zip` | Manifest to upload |
| `foreman_rh_subscription_manifest_refresh` | `false` | Re-upload the manifest automatically; it sometimes fails and is only needed when the manifest changed |
| `foreman_redhat_cdn_url` | `https://cdn.redhat.com` | Upstream source for Red Hat repositories |
| `foreman_redhat_repositories` | `[]` | Repositories to sync, with optional `releasever`/`basearch` filters |
| `foreman_redhat_products` | `[]` | Red Hat products to enable, with optional `download_policy` |
| `foreman_products` | `[]` | Products and their repositories; supports `proxy`, `gpg_key`, `no_gpg_key`, `no_sync`, `rolling`, `download_policy` and the repository TLS fields |
| `foreman_composite_content_views` | `[]` | Composite content views and their components; the name must contain the OS name and major version to be used for deployment |
| `foreman_activation_keys` | `[]` | Activation keys per lifecycle, with content view, release version, overrides and host collections |

### Host deployment

| Variable | Default | Description |
|---|---|---|
| `foreman_configure_deployment` | `true` | Umbrella switch for the DHCP, TFTP and DNS slices |
| `foreman_instance_deploy_interfaces` | `[]` | Interfaces on the provisioning network; drives the Kea listen interfaces, the DHCP API address, the TFTP servername and `foreman_instance_deploy_address`. An empty list falls back to the default IPv4 address and leaves Kea in API-only mode |
| `foreman_instance_deploy_address` | first address of `foreman_instance_deploy_interfaces`, else the default IPv4 address | Address the deployment advertises |
| `foreman_default_pxe_loader` | `Grub2 UEFI HTTP` | PXE loader for every host group; override per OS with `foreman_operating_systems[].pxe_loader` |
| `foreman_deploy_networks` | three example networks | Domains and subnets, the Kea subnets and pools, and the addresses and DNS servers handed to clients. Per network: `name`, `address`, `range_start`, `range_end`, `network_gateway`, `auth_nameserver`, `dns_primary`, `dns_secondary`, `dns_zone`, `boot_mode`, `locations`, `smart_proxy`, and optionally `dhcp_range_start`/`dhcp_range_end` to keep Kea's pool apart from Foreman's own range |
| `foreman_deploy_root_pass` | `SuperSecretPassword` | Root password set on every deployed machine |
| `foreman_partition_tables` | `[]` | Partition tables to create; the first one is used by all host groups |
| `foreman_operating_systems` | one CentOS 7 example | Operating systems to provision: `name`, `major_version`, `arch`, `os_family`, `partitions`, `root_pass`, `parameters`, `kickstart`, `kickstart_repo` or `path`, and `pxe_loader` |

### DHCP (Kea)

| Variable | Default | Description |
|---|---|---|
| `foreman_deploy_dhcp` | `foreman_configure_deployment` | Maintain Kea and wire the proxy |
| `foreman_deploy_dhcp_host` | this host | System the Kea server is installed on |
| `foreman_deploy_dhcp_api_address` | `foreman_instance_deploy_address` | Address the HTTP control socket binds to and the proxy uses |
| `foreman_deploy_dhcp_api_port` | `18000` | Control socket port; 8000 stays with the proxy's HTTP listener |
| `foreman_deploy_dhcp_api_user` | `kea` | Control socket user |
| `foreman_deploy_dhcp_api_password` | `changeme` | Control socket password |
| `foreman_deploy_dhcp_valid_lifetime` | `3600` | Lease lifetime in seconds |
| `foreman_deploy_dhcp_log_severity` | `INFO` | Kea log level; `DEBUG` shows why a request is dropped |
| `foreman_deploy_dhcp_database_type` | `postgresql` | `postgresql` or `memfile` |
| `foreman_deploy_dhcp_db_host` | `127.0.0.1` | PostgreSQL host |
| `foreman_deploy_dhcp_db_port` | `5432` | PostgreSQL port |
| `foreman_deploy_dhcp_db_name` | `kea` | Kea database |
| `foreman_deploy_dhcp_db_user` | `kea` | Database user |
| `foreman_deploy_dhcp_db_password` | `changeme` | Password of that user |
| `foreman_deploy_dhcp_db_admin_user` | `postgres` | Admin user used to create the database and the role |
| `foreman_deploy_dhcp_db_admin_password` | `''` | Admin password; empty reads it from the podman secret below |
| `foreman_deploy_dhcp_db_start_timeout` | `300` | Seconds the unit waits for the database port at start |
| `foreman_deploy_dhcp_db_restart_delay` | `10` | Seconds between restarts of `kea-dhcp4` |
| `foreman_deploy_dhcp_db_max_reconnect_tries` | `60` | Reconnect attempts once the connection is lost |
| `foreman_deploy_dhcp_db_reconnect_wait_time` | `2000` | Milliseconds between those attempts |
| `foreman_deploy_postgresql_secret` | `postgresql-admin-password` | Podman secret the deployment mounts into the PostgreSQL container |
| `foreman_deploy_postgresql_secret_host` | `inventory_hostname` | Host the secret exists on |
| `foreman_deploy_dhcp_proxy_url` | Kea API URL | Value passed to the `dhcp` feature |
| `foreman_deploy_dhcp_verify_ssl` | `false` | TLS verification for that connection |
| `foreman_deploy_dhcp_http_timeout` | `5` | HTTP timeout for that connection |

### TFTP, HTTP Boot and DNS

| Variable | Default | Description |
|---|---|---|
| `foreman_deploy_tftp` | `foreman_configure_deployment` | Maintain the TFTP server and enable the feature |
| `foreman_deploy_tftp_host` | this host | System the daemon runs on |
| `foreman_deploy_tftp_package` | `tftp-server` | Package providing the socket-activated daemon |
| `foreman_deploy_tftp_root` | `/var/lib/tftpboot` | TFTP root; the vendor unit jails there |
| `foreman_deploy_tftp_servername` | `foreman_instance_deploy_address` | Address DHCP and TFTP advertise |
| `foreman_deploy_tftp_uefi_bootloader_package` | `grub2-efi-x64` | Package that provides the UEFI loader |
| `foreman_deploy_tftp_uefi_bootloader_source` | `/boot/efi/EFI/redhat/grubx64.efi` | UEFI loader to publish |
| `foreman_deploy_tftp_uefi_boot_file` | `grub2/grubx64.efi` | Path inside the root; handed to UEFI clients as boot file and used in the HTTP Boot URL |
| `foreman_deploy_tftp_bios_bootloader_package` | `syslinux` | Package that provides the BIOS loader |
| `foreman_deploy_tftp_bios_bootloader_source` | `/usr/share/syslinux` | Directory the BIOS files are copied from |
| `foreman_deploy_tftp_bios_bootloader_files` | `['pxelinux.0', 'ldlinux.c32', 'menu.c32', 'libutil.c32']` | Files copied into the root: the loader, its module and the menu the global template uses |
| `foreman_deploy_tftp_bios_boot_file` | `pxelinux.0` | Boot file handed to everything that does not announce UEFI |
| `foreman_deploy_httpboot` | `false` | UEFI HTTP Boot instead of TFTP PXE |
| `foreman_deploy_dns` | `foreman_configure_deployment` | Enable the `dns` feature |
| `foreman_deploy_dns_keyfile` | `/etc/rndc.key` | RNDC key; mounted into the proxy as `/etc/foreman-proxy/rndc.key` |
| `foreman_deploy_dns_server` | this host's FQDN | Authoritative server for the zones; not a recursor |

### Authentication

| Variable | Default | Description |
|---|---|---|
| `foreman_authentication_type` | `none` | `none`, `ldap`, `ipa` or `ipa_with_api`; the IPA variants differ in whether the API accepts Kerberos/PAM |
| `foreman_ipa_server` | `ipa.example.com` | IPA server the system is already joined to |
| `foreman_ldap_config` | example dict | Passed to `theforeman.foreman.auth_source_ldap` |
| `foreman_external_admin_group` | `org_foreman_admins` | Group in the external source |
| `foreman_admin_group` | `foreman_admins` | Usergroup created in Foreman |
| `foreman_admin_group_superuser` | `true` | Make its members superusers; this nullifies `foreman_admin_group_roles` |
| `foreman_admin_group_roles` | `[]` | System roles assigned to those members |

### Smart Proxy record

| Variable | Default | Description |
|---|---|---|
| `foreman_smart_proxy_location` | `Example Location` | Location of the server's own Smart Proxy |
| `foreman_smart_proxy_lifecycles` | `foreman_lifecycle` plus `foreman_infrastructure_lifecycle` | Lifecycle environments for that Smart Proxy |
