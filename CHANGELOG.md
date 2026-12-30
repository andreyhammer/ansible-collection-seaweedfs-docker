# Changelog

## 0.2.0 (2026-12-30)

- New optional role and playbook `firewall`: closes the SeaweedFS ports of every node for all but the cluster nodes and
  `firewall_admin_sources`, in its own nftables table.
- The dependencies in `requirements.yml` are installed from GitHub while galaxy.ansible.com is compromised.
- Examples of nginx in front of the cluster: `examples/nginx/`.

## 0.1.12 (2026-12-02)

- Fixed the secrets check that `rolling_update` runs before it starts: it failed with `'master_project_dir' is
  undefined` for an inventory whose `*_config_files` refer to a `*_project_dir` variable, because the check read those
  lists from the `common` role, which does not have the defaults of the owning role. Each of the master, filer, admin,
  volume and worker roles now has its own `secrets_preflight` tasks that pass their own `*_config_files` to the common
  check, and the playbook runs the tasks of the host's role.
- The master role refuses a `master_default_replication` that is not empty or at most three digits (value up to 255).
  SeaweedFS reads only the first three digits and silently ignores the rest, so a value such as `"010004"` ran as
  `"010"`; the Rust volume server rejects it. The example in `docs/CONFIGURATION.md` had that value and now shows `"010"`.

## 0.1.11 (2026-11-19)

- The wait for the EC shards after a volume server start no longer polls the shard count at the master. That count keeps
  changing while the EC and balance workers add, move and remove shards, so the wait ran up to the timeout (25 minutes
  on a server with 35 000 shards while the workers were running). It now ends when the container log has been quiet
  for `volume_ec_log_quiet_seconds` (15, checked every `volume_ec_log_poll_seconds`, 5): the server loads its EC volumes
  and sends them to the master in one wave, about a minute after the start. The master must also list some shards of
  the server. A log without any registration line is waited for `volume_ec_log_grace_seconds` (120), then only the
  master check is left. `volume_ec_settle_seconds` is removed.
- `rolling_update` upgrades the workers at the same time instead of one by one: they hold no data, and one by one took
  about a minute each (20 minutes for 21 workers). `-e rolling_update_worker_serial=1` (or a number or a percentage)
  restores the old pace. Masters, filers, the admin server and the volume servers still go one at a time.
- `rolling_update` checks the secrets before it changes anything: an empty admin password when
  `admin_require_password` is set, and an empty key in any `[jwt.filer_signing]` section of the config files
  (`*_config_files`) of the hosts in the run. A missing secret used to stop the run only when it reached the admin
  server, after the masters and filers were already upgraded. The check prints no secret; the message names the
  variable to export.

## 0.1.10 (2026-11-19)

- `rolling_update` without `target_group` upgrades every group in one run, in the documented order (master with the
  leader last, filer, admin, volume, worker) and stops at the first failure. It used to upgrade only the `volume`
  group, so a full upgrade needed five runs. `-e target_group=<group>` still upgrades a single group. The play of one
  group moved to `playbooks/rolling_update_group.yml`, which `rolling_update` imports once per group; it is not meant
  to be run on its own.

## 0.1.9 (2026-11-11)

- No functional change to the roles apart from one task name: the maintenance mode task is now called
  `Set maintenance mode: ON` / `OFF`, because ansible-lint (production profile) allows a template only once, at the
  end of a task name. The 0.1.8 tag does not pass lint and the integration test; this release does.
- Long YAML lines are wrapped (yamllint) and the integration test is adapted to the skip of up-to-date instances
  (`rolling_update_force=true` where it re-runs the same version) and to the pre-flight play (the failure-path test
  counts the hosts that reached the upgrade instead of the hosts listed in the recap).

## 0.1.8 (2026-11-10)

- The maintenance mode task is named after what it does ("Maintenance mode ON for <host>" / "OFF"); it used to have
  the same title for both.
- `rolling_update` skips an instance whose container already runs the requested image and is running (no maintenance
  mode, no redeploy, no wait for the EC shards). A repeated run after a failure used to go through every server again.
  `-e rolling_update_force=true` restores the old behaviour. Configuration changes are applied by `site`, not by
  `rolling_update`.
- `rolling_update` and `volume_rolling_restart` check every volume server before the first one is touched: the data and
  index directories are read (`volume_preflight_timeout`), and files that the container user does not own are looked
  for (the same test that main.yml refuses to start on; skipped with `volume_fix_ownership` or
  `volume_check_ownership: false`). A disk that dropped out, a file system that was shut down after I/O errors or
  foreign files used to be found only when the run reached that server, after others had been restarted; now the run
  stops before anything is changed. The stop message of a failed server also lists the failed item and its error
  instead of only "One or more items failed".
- `volume`: the wait for a restarted server's EC shards no longer compares the master's count with the number before
  the restart. It failed on healthy servers when the cluster moved or expired shards in the meantime (an EC worker
  moving shards, TTL). The wait now ends when the number the master lists is not zero and has not changed for
  `volume_ec_settle_seconds` (new, default 60); `volume_ec_register_timeout` is still the limit. A server that comes
  back with fewer shards than before is no longer stopped on that alone: the run prints both numbers.

## 0.1.7 (2026-11-04)

- New playbook `volume_rolling_restart`: restarts the volume servers one at a time without an upgrade. Each server is put
  in maintenance mode, its container is restarted (`docker compose restart`, not recreated, so configuration and image
  stay as they are), and the play waits for its port, its registration in the master and its EC shards before the next
  server (`volume_ec_check`, `volume_ec_register_timeout`, as in `rolling_update`); it stops at the first failure. Use
  `--limit` for a single server. The wait steps moved from `main.yml` into `wait_ready.yml`, shared by the start and
  the restart. The integration test restarts two servers with `--limit` and checks that a third one is left alone
  (SeaweedFS 4.52).

## 0.1.6 (2026-11-04)

- `worker`: new job suffix `adminscript` (job type `admin_script`, one per cluster). With an admin server connected the
  masters skip their `[master.maintenance]` scripts and a worker of type `admin_script` runs them instead; without one
  nothing runs `fs.log.purge`, so the filer metadata log (`/topics/.system/log`) grows without limit (about 0.5 GiB a
  day on a cluster with 10 million files). The docs explain that the script is set in the admin UI, that its default
  includes `volume.fix.replication -apply` and `volume.deleteEmpty -apply` and must be reviewed first, and recommend
  `fs.log.purge -daysAgo=30`. The integration test deploys the worker and checks that it registers (SeaweedFS 4.52).
- Removed a trailing blank line in `playbooks/rolling_update.yml` that failed yamllint in CI for 0.1.5.

## 0.1.5 (2026-11-03)

- Downgrade guard: every role refuses to replace an existing container with an older release (numeric tags such as
  `4.52` are compared; `latest` and custom tags are not). `rolling_update -e seaweed_version=X` takes the version from
  the command line, so a stale `seaweed_version` in the inventory would otherwise roll the cluster back on the next
  `site` run. `seaweed_allow_downgrade: true` allows a deliberate rollback.
- `rolling_update`: the master leader is looked up from the first master host instead of the control node, which cannot
  always reach the cluster network.
- `rolling_update` ends with a reminder to set `seaweed_version` in the inventory, because the version came from `-e`.
- Integration test: also runs the downgrade guard and passes on SeaweedFS 4.52.

## 0.1.4 (2026-10-29)

- `admin`: new `admin_require_password` (default `false`). With `true` the role fails when the admin password is empty,
  instead of silently recreating a protected admin server without a password after a run in a shell that lacks
  `SEAWEED_ADMIN_PASSWORD`. The integration test enables it and checks the refusal.
- `volume`: with `volume_entrypoint` set, the check for files that belong to another user is skipped, but the two tasks
  that read its result still evaluated their loop and failed on the skipped results ("object of type 'dict' has no
  attribute 'stdout'"), so such a volume server could not be deployed.

## 0.1.3 (2026-10-26)

- `admin`: the check "workers must reach the admin server" now requires `admin_bind_ip` (or `admin_allow_insecure_bind`
  without a password). A password alone opens only the web UI: SeaweedFS binds the worker gRPC port to `-ip`, which is
  `127.0.0.1` by default, so with a password only no worker could connect (seen on 4.48 to 4.50). The example inventory
  sets `admin_bind_ip`.
- Documented that SeaweedFS 4.49 and later accept workers on other hosts only with `jwt.filer_signing.key` (the same
  `security.toml` in the admin and the workers) and how to set it up.
- Integration test: checks that every worker registers with the admin server, deploys the JWT key, runs against 4.50, and
  calls `ec.encode` with `-shardReplicaPlacement=000` (4.50 enforces the master's default replication for shards and
  refuses to encode a volume when three racks cannot satisfy `010`).

## 0.1.2 (2026-10-23)

- `disks`: `xfsprogs` is installed with `ansible.builtin.package` (apt, dnf, ...) instead of `apt`, after detecting the
  package manager, so `prepare_disks` works on the Red Hat family too.
- Documented the systems checked so far (Debian 12 and Rocky Linux 9.8) and what the Red Hat family needs
  (SELinux). Rocky Linux 9.8 was run on three virtual machines through
  deployment, rolling updates, a reboot and the 3 -> 5 -> 3 masters procedure; no change to the roles was needed.
- Ubuntu 24.04 was run the same way on three virtual machines (deployment, rolling updates of every group, masters
  3 -> 5 -> 3, a reboot); no change to the roles was needed.
- Documented that the admin server of SeaweedFS 4.47 listens on `127.0.0.1` only unless `admin_bind_ip` is set.

## 0.1.1 (2026-10-22)

- Documentation only: the README introduction mentions volume servers and erasure coding, states that the project is
  maintained on a best-effort basis, and `docs/INSTALL.md` describes installing the release archive.
- Every role has a `README.md` (Ansible Galaxy refuses to import a collection whose roles have none).
- First version published on Ansible Galaxy.

## 0.1.0 (2026-10-22)

- Initial implementation: roles `common`, `master`, `filer`, `admin`, `volume`, `worker`.
- Playbooks `site`, `rolling_update`, `add_node`.
- Explicit image variant (`seaweed_large_disk`, no default) with a guard against switching it on an existing container.
- Dry run (`--check`) support, including on nodes where nothing is deployed yet.
- Filer: PostgreSQL mode disables the built-in `leveldb2` store; waits for the S3 gateway port when S3 is enabled.
- Admin: password / insecure-bind handling and an early error when workers cannot reach the admin server.
- Integration tests on disposable nodes covering deploy, idempotence, dry run, variant guard, rolling update order
  (masters: leader last), admin authentication, filer with PostgreSQL and S3, for both image variants.
- `CONTRIBUTING.md` and issue templates.
- Early rejection of an even number of masters; documented and tested procedure for adding two masters to a running
  cluster, and for adding a brand-new node with `add_node` by its inventory group.
- Role `disks` and playbook `prepare_disks`: formats blank disks with XFS (only with `disks_format=true`), mounts them by
  label and writes `/etc/fstab`; refuses disks that carry any signature.
- `remove_masters` handles the raft leader (stops it first; a leader cannot remove itself).
- One Compose project (`compose_project_name`, default `seaweed`) per node, service name = container name, and a node
  file `<docker_compose_dir>/compose.yaml` that includes every container, for `docker compose ps|restart|up -d` by
  hand. Containers from the earlier per-directory layout are moved into the project on the next run.
- `/data` is no longer created on the host (only `docker_compose_dir`).
- The roles do not change kernel parameters (no sysctl); `common_sysctl` does not exist.
- `seaweed_ip`: cluster address that may differ from `ansible_host` (defaults to it).
- Configurable extra options: `<role>_extra_args`, `<role>_environment` (plus global `seaweed_environment`),
  `<role>_extra_volumes`, `<role>_config_files`, `<role>_logging`, `seaweed_localtime`, and dedicated variables for
  `-defaultReplication`, `-volumeSizeLimitMB`, `-index`, `-dataCenter`, `-preStopSeconds`, `-minFreeSpace`,
  `-s3.idleTimeout`, `-adminUser`, worker `-id` and the volume entrypoint. Volume servers now always get `-max`
  (`0` is passed explicitly instead of omitted). `compose.yaml` files are written with mode `0600`.
- Volume: pre-start check that data and index dirs hold no files owned by someone else (`volume_check_ownership`),
  with an optional repair (`volume_fix_ownership`).
- Removed the unused `common_seaweed_user` variable and the unused sysctl handler. Worker metrics (`worker_metrics_port`)
  are covered by the integration tests.
- Documented that worker registration in the admin server is not verified by the collection (check the admin UI).
- Volume: after every start the role waits until the master lists the erasure coding shards the server had before
  (`volume_ec_check`, `volume_ec_register_timeout`); a rolling update stops if they do not come back.
- Example inventory moved to `examples/inventory/` (five nodes: 3 masters, 3 filers with PostgreSQL, admin, 3 EC workers,
  15 volume servers over five racks in one data center) and lists every option of each component, commented out with
  its default, in `group_vars/`. `secrets.env.example` moved out of the inventory directory, where Ansible parsed it.
- Playbook `remove_masters`: removes masters from the raft cluster in pairs (one at a time) and stops their containers;
  tested together with adding them (3 -> 5 -> 3).
- Test: default replication `010` across racks (two copies in different racks), a real `filer.toml` (PostgreSQL), a
  `master.toml` and an `-options` file. Documentation corrected: `-options` takes `name=value` lines, while TOML configs
  are mounted into `/etc/seaweedfs/`; SeaweedFS silently skips a TOML file with a syntax error.
- Volume containers get a `stop_grace_period` (`volume_stop_grace_seconds`, default `-preStopSeconds` + 30 s). Docker's
  default of 10 s killed the server while it was still in its pre-stop sleep, before it closed its files and indexes.
- `volume_index_dir` is empty by default: no `-dir.idx`, the index files stay next to the data. When set, the host
  directory (for example `<container dir>/idx`) is mounted at `/idx` in the container (earlier the fixed `index` and
  `/cache`; `/idx` is the name the official Helm chart uses). The volume role refuses to run when an `index` or `idx`
  directory with files exists in the container directory and is not the configured one, so an empty or missing index is
  never started by accident.
- CI: lint, syntax and sanity checks on every push and pull request; the integration test runs on pushes that change
  the code, weekly and on demand. Status badges in the README.
- The minimum `ansible-core` is 2.17 (the minimum of `community.docker` 5), not 2.15 as stated earlier.
