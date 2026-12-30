# nginx in front of the cluster (example)

The collection does not install nginx, keepalived or certificates. S3 listens only on the node's own address,
so a virtual IP needs a proxy. These templates take the addresses and ports from the inventory:

- `s3.conf.j2`: S3 over HTTPS, balanced over all filers, path-style requests;
- `admin.conf.j2`: the admin UI, and optionally the master, volume server and filer pages.

Set `nginx_seaweedfs_ui_allow` only when the cluster addresses cannot be reached directly (a separate cluster
network). Otherwise leave it unset and open those pages on the nodes: proxying them adds nothing.

nginx (1.25.1 or newer, from nginx.org: the templates use `http2 on` and the `main` log format) and the
certificates must already be on the nodes. Copy the templates next to your playbook and add a play:

```yaml
- name: SeaweedFS virtual hosts
  hosts: seaweed_nodes          # the machines that run nginx
  vars:
    nginx_s3_server_name: s3.example.com
    nginx_s3_certificate: /etc/nginx/ssl/example.com.crt
    nginx_s3_certificate_key: /etc/nginx/ssl/example.com.key
    nginx_admin_server_name: seaweedfs.example.com
    nginx_admin_certificate: /etc/nginx/ssl/example.com.crt
    nginx_admin_certificate_key: /etc/nginx/ssl/example.com.key
    # Only for a separate cluster network: who may open /master/N, /volume/N and /filer/N.
    # nginx_seaweedfs_ui_allow: [192.0.2.0/24]
  tasks:
    - name: Deploy the virtual hosts
      ansible.builtin.template:
        src: "{{ item }}.j2"
        dest: "/etc/nginx/conf.d/{{ item }}"
        mode: "0644"
      loop: [s3.conf, admin.conf]
      register: nginx_conf

    - name: Check the nginx configuration
      ansible.builtin.command: nginx -t
      changed_when: false

    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
      when: nginx_conf is changed
```
