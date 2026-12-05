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

* `install_prep_foreman.yml` — Foreman-only preparation: the `foreman-release` and `katello-repos` repositories from `foreman_repo_base_url`/`foreman_release_version`, package update, the `foremanctl` package, and no `--flavor` (upstream takes it from the deploy playbook)
* `install_prep_satellite.yml` — Satellite-only preparation: `satellite-cli` and `satellitectl` packages, the `RH-Satellite-6` firewalld service, the `registry.redhat.io` login and `--flavor satellite`
* `install_container.yml` — everything both share: the initial admin/organization/location options, the TLS certificate options, the `/etc/hosts` fixes and the `{{ foreman_deploy_cli }} deploy` run

Both server types are installed with the same command, `foreman_server_type` selects the preparation:

```yaml
- hosts: 'foreman'
  tasks:
    - ansible.builtin.import_role:
        name: 'foreman'
        tasks_from: 'install.yml'
```

Separate Smart Proxies and Capsules are out of scope for now: the install tasks only cover the server, and the role's proxy related configuration applies to the server's own Smart Proxy record.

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
    * UEFI: works with the default `pxe_loader: 'Grub2 UEFI HTTP'`, see [HTTP Boot](#http-boot).

  * HyperV:
    * Gen1 (BIOS): works up to CentOS7 with `pxe_loader: 'PXELinux BIOS'`, CentOS8 and up requires Gen2.
    * Gen2 (UEFI): works with the default `pxe_loader: 'Grub2 UEFI HTTP'`, see [HTTP Boot](#http-boot).

* Boot local
  * KVM
    * BIOS: works fine with `pxe_loader: 'PXELinux BIOS'`.
    * UEFI: works with `pxe_loader: 'Grub2 UEFI'` (TFTP) or the default `'Grub2 UEFI HTTP'`.

  * HyperV:
    * Gen1: works fine.
    * Gen2: works fine, you must disable SecureBoot.

For BIOS-only fleets override `foreman_default_pxe_loader`, or set `pxe_loader` per OS in `foreman_operating_systems`.

## HTTP Boot
The role configures UEFI HTTP Boot by default: the firmware retrieves the boot loader over HTTP instead of TFTP. Host discovery and iPXE are not configured by this role.

What the role sets up:

* `pxe_loader: 'Grub2 UEFI HTTP'` on each host group (`foreman_default_pxe_loader`, overridable per OS with `foreman_operating_systems[].pxe_loader`)
* the `PXEGrub2` and `PXELinux` global default templates and the corresponding `global_PXEGrub2` / `global_PXELinux` settings
* `httpboot_proxy`, `tftp_proxy` and `template_proxy` on each subnet (all defaulting to the network's `smart_proxy`)
* `default_pxe_item_global: 'local'`, so unknown hosts fall back to local boot

The DHCP and TFTP servers are provided by this role (see the sections below), so the boot chain is complete except for these two pieces:

* The DHCP reservation carries the boot URL in the boot file option (option 67), for example `http://<smart proxy>:8000/httpboot/grub2/grubx64.efi`. The role's Kea setup is the DHCP server; when the deployment provides the `dhcp` feature the Smart Proxy writes that reservation, with the URL rendered from the host's PXE loader. On a deployment without the `dhcp_kea` provider you add the reservation and its `boot-file-name` to Kea yourself.
* The Smart Proxy has to serve `/httpboot` on port 8000. The `httpboot` module ships with the proxy image and only needs `:enabled: true` in `settings.d/httpboot.yml` (serving the TFTP root), a `:http_port: 8000` HTTP listener and `grub2/grubx64.efi` in that root. HTTPBoot serves the same files as TFTP, so the TFTP feature is still required even when no TFTP daemon is used for booting. There is no `httpboot` deployment feature yet (draft foremanctl#518), so on current builds this is a manual step: the proxy image has the module, the deployment cannot enable it. `templates` and `tftp` are available as deployment features (foremanctl >= 3.4), see below.

## DHCP (Kea)
`foreman_deploy_dhcp: true` makes this role maintain a **Kea** DHCPv4 server and gives the Smart Proxy the `dhcp_kea` provider, so Foreman owns the host reservations while this role owns the static configuration. Kea is the only DHCP server this role supports: ISC DHCP is end-of-life and no longer ships with EL10, and there is no provider selection.

The Kea side is rendered by the role from `foreman_deploy_networks` into `/etc/kea/kea-dhcp4.conf` on `foreman_deploy_dhcp_host`:

* one `subnet4` per network with the first pool from `range_start`/`range_end` and the `routers`, `domain-name` and `domain-name-servers` options
* the HTTP control socket (`foreman_deploy_dhcp_api_address`/`_port`, HTTP basic auth) and the `lease-database` / `hosts-database` (PostgreSQL by default, memfile supported), plus the `libdhcp_host_cmds.so` and `libdhcp_lease_cmds.so` hooks that let the Smart Proxy manage reservations
* the `dhcp` firewalld service (67/udp, once `foreman_instance_deploy_interfaces` is set) and the API port. The API address, the Kea listen interfaces and the TFTP `servername` all derive from `foreman_instance_deploy_interfaces`; an empty list leaves Kea in API-only mode
* `kea`, `kea-hooks` and, for the PostgreSQL backend, `python3-psycopg2`. When `foreman_deploy_dhcp_db_admin_password` is empty the admin password is read from the `postgresql-admin-password` podman secret that the containerized deployment already mounts into the PostgreSQL container

The Smart Proxy side is a deployment feature, not something the role writes by hand (`foreman_deploy_dhcp_proxy_configure`):

```sh
foremanctl deploy --add-feature dhcp \
  --foreman-proxy-dhcp-kea-url http://kea.example.com:8000/ \
  --foreman-proxy-dhcp-kea-username kea --foreman-proxy-dhcp-kea-password … \
  --foreman-proxy-dhcp-kea-verify-ssl false --foreman-proxy-dhcp-kea-http-timeout 5
```

The role derives those arguments from `foreman_deploy_dhcp_proxy_url`, `foreman_deploy_dhcp_api_user`, `foreman_deploy_dhcp_api_password`, `foreman_deploy_dhcp_verify_ssl` and `foreman_deploy_dhcp_http_timeout`, and adds `--flavor satellite` when `foreman_server_type` is `satellite`. The deployment renders `settings.d/dhcp.yml` (enables the module, provider fixed to `dhcp_kea`) and `settings.d/dhcp_kea.yml` (API URL and credentials) into the proxy container and restarts it.

What that requires, and what happens without it:

* the `dhcp` deployment feature (foremanctl#531) and the `dhcp_kea` provider in the proxy (smart-proxy 5.1, merged 2026-11-23). The role probes `foreman_deploy_cli features` first and prints a warning instead of failing when the feature is missing
* a proxy without the provider disables the whole module and logs `Disabling all modules in the group ['dhcp']: following providers are not available ['dhcp_kea']`, so no DHCP feature is advertised. Until the deployment is updated, the fallback is to manage the Kea reservations yourself and set the subnet to `ipam: None`
* the API port defaults to 8000, the same port the proxy needs for `templates` and `httpboot`; move it with `foreman_deploy_dhcp_api_port` if you enable those
* provider limitations: Kea 3.0 or newer, global reservations unsupported, only the first pool of each subnet is used

## TFTP
`foreman_deploy_tftp: true` installs a TFTP server on `foreman_deploy_tftp_host` and enables the deployment's `tftp` feature, so Foreman can write the per-host boot files (`grub.cfg-<mac>`, `pxelinux.cfg/01-<mac>`) that clients fetch.

The role maintains the daemon, which the containerized deployment deliberately leaves alone:

* the `tftp-server` package and the socket-activated `tftp.socket`
* the TFTP root (`foreman_deploy_tftp_root`, default `/var/lib/tftpboot`); an empty directory is created, and an `ExecStart` override re-jails `in.tftpd` if you point it elsewhere
* the `tftp` firewalld service (69/udp)
* the TFTP `servername`, taken from the first of `foreman_instance_deploy_interfaces` (fallback: the default IPv4 address), so DHCP and TFTP advertise the address on the provisioning network

The proxy side is a deployment feature again (`foreman_deploy_tftp_proxy_configure`, foremanctl#975, foremanctl >= 3.4):

```sh
foremanctl deploy --add-feature tftp \
  --tftp-root /var/lib/tftpboot --tftp-servername <provisioning address>
```

It chowns the root to the Smart Proxy container user, labels it `public_content_rw_t`, keeps that ownership across tmpfiles runs, mounts the root into the proxy container and renders `settings.d/tftp.yml`. The role no longer touches any of that: the old secret/drop-in approach is gone. It probes `foreman_deploy_cli features` and warns instead of failing when the installed CLI does not provide the feature.

The daemon stays read-only: the Smart Proxy writes the files, `in.tftpd` only serves them, which is why `tftp-server`'s default `--permissive --read-only` unit is left alone. For UEFI clients `Grub2 UEFI` expects `grub2/grubx64.efi` in that root; nothing ships it in a containerized deployment, so copy it from `grub2-efi-x64` (or boot over HTTP with `Grub2 UEFI HTTP` once the httpboot module is enabled).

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
