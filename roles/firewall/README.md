# firewall

Optional. SeaweedFS has no password on the master, volume server and filer ports: anyone who reaches them can read
and delete files. This role closes the SeaweedFS ports of a node (HTTP and gRPC) for everyone except the cluster nodes
and `firewall_admin_sources`. SSH and all other ports are not touched, and the rules live in their own nftables table
(`inet seaweedfs`), next to the rules of Docker. IPv4 only.

Run it with the playbook, which visits every node once:

```bash
ansible-playbook andreyhammer.seaweedfs_docker.firewall -e '{"firewall_admin_sources": ["192.0.2.10"]}'
```

Ports come from the inventory variables of the aliases on the node. Ports opened through `*_extra_args` (metrics, for
example) belong in `firewall_extra_ports`. All variables are in `defaults/main.yml`.

Run it again after adding a node or a component. A node that is not in the others' rules yet cannot join: when a node
is added, run `firewall` for the whole cluster before `add_node`.

Remove everything with `-e firewall_state=absent`, or unload the rules by hand on a node with
`nft delete table inet seaweedfs`.
