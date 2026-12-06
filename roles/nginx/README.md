nginx
=====

Installs nginx on a RHEL/CentOS server and creates one site per entry in `nginx_sites`.

Requirements
------------

- RHEL/CentOS (uses `yum` and EPEL).
- Root access on the target (`become: true` in the playbook).

Role variables
--------------

| Variable | Default | Role |
|---|---|---|
| `mavariable` | `Ludovic-tech` | Text shown on each site's home page |
| `nginx_port` | `80` | Port nginx listens on |
| `nginx_sites` | `[ipssi.form, ipssi.dev]` | Sites to create |
| `nginx_web_root` | `/usr/share/nginx` | Parent folder of the sites' files |
| `nginx_open_firewall` | `true` | Open the port in firewalld if it is running |

For each site, the role writes:
- `/etc/nginx/conf.d/<site>.conf` (from `templates/server.conf.j2`)
- `<nginx_web_root>/<site>/index.html` (from `templates/index.html.j2`)

Example
-------

    - hosts: web
      become: true
      roles:
        - nginx

To test a site from your machine, point its name at the server, for example in `/etc/hosts`:

    192.168.56.104  ipssi.form ipssi.dev
