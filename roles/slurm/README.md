# clip.slurm

This Ansible role is used to have a fully functional SLURM Cluster

## Role Variables

`role_slurm_service_enabled`: checks whether `role_slurm_service` is enabled

`role_slurm_service`: name of the slurm service e.g. `slurmd`

`role_slurm_control_host`: ansible host name of the controller e.g `"{{ groups['cluster_control'] | first }}"`

`role_slurm_db_host`: ansible host name of the slurmdbd e.g `"{{ groups['cluster_db'] | first }}"`

`role_slurm_partitions`: list of slurm partitions

`role_slurm_cluster_name`: name of the cluster

`role_slurm_enable`:

* `db`: whether to enable db host
* `control`: whether to enable control host
* `batch`: whether to enable compute nodes
* `runtime`: whether to enable SLURM runtime

`slurm_install_packages`: whether to create the slurm user and group, remove the libjwt 1.x version lock and install the
packages (`tasks/packages.yml`). Default: `true`. Set it to `false` on hosts whose image already has them, for
example at first boot from an image built with `tasks_from: install.yml`: the role then makes no package manager
call of its own. The node tasks of `install.yml` (the slurmd topology probe and its local fact) run either way.
On the database host (`slurm_enable.database`) the role still includes `geerlingguy.mysql`, which installs MariaDB
with `yum` regardless of this variable.

Partitions and slices
---------------------

Nodes are grouped into `slurm_nodegroups`, one per inventory group `<slurm_cluster_name>_<nodegroup>`.
Each node gets the feature `nodegroup_<nodegroup>` and `NodeSet=nodegroup_<nodegroup>` selects it. A partition
in `slurm_partitions` takes the nodegroups in `nodegroups` (default: the nodegroup with the partition's name).

A partition can also list nodes directly in `nodes`, as names or Slurm hostlist expressions. This makes it a
slice that can be changed in the variables alone, without moving nodes between inventory groups:

    slurm_partitions:
      - name: c
        nodegroups: [c3]
      - name: grid
        nodes: cbe-c3-[13-18]
      - name: debug
        nodes: [cbe-c3-1, cbe-g5-1]
        exclusive: false

The nodes of a slice get the feature `partition_<name>` and the partition uses `NodeSet=partition_<name>`, plus
the nodegroups in `nodegroups` if set (default: none). A slice is exclusive unless `exclusive: false`: its nodes
don't get the `nodegroup_<nodegroup>` feature, so they leave the partitions built from their nodegroup (`c` above
then has c3-1 to c3-12). A node can be in only one exclusive slice. A shared slice adds its nodes without removing
them from other partitions.

Dynamic nodes register their features when slurmd registers, so a node moving in or out of a slice keeps its old
partitions until its node record is deleted (`scontrol delete nodename=<node>`) and slurmd restarted with the new
`/etc/sysconfig/slurmd`. Static nodes pick up the change with the next `slurm.conf` update.

Per-node features
-----------------

`slurm_node_features` (default `[]`) adds features to a single node on top of the `features` of its nodegroup.
Set it as a host variable or as a group variable of an inventory group that only selects some nodes of a
nodegroup, for example the GPU nodes whose GPUs are split into MIG slices:

    # inventory/groups
    [mig_b200]
    cbe-g5-1
    cbe-g5-2

    # inventory/group_vars/mig_b200/slurm.yml
    slurm_node_features: [mig]

Use an inventory variable (host or group): `slurm.conf` is rendered on the controller from `hostvars`, so a
value set only in play `vars`, `include_role` vars or `set_fact` on the node is not seen there. Features listed
both in the nodegroup and in `slurm_node_features` appear once. The node stays in its nodegroup and partitions. As
with slices, a dynamic node keeps the features it registered
with until its node record is deleted and slurmd is restarted.

SSH access to compute nodes (pam_slurm_adopt)
---------------------------------------------

On compute nodes (`slurm_enable.batch`) the role adds `pam_slurm_adopt` and `pam_access` to `/etc/pam.d/sshd`, so
users can SSH only to nodes where they have a job, and the session is adopted into that job. Members of
`slurm_ssh_access` and `ansible_user` may log in without a job.

As the [Slurm documentation](https://slurm.schedmd.com/pam_slurm_adopt.html#PAM_CONFIG) asks, the role also removes
`pam_systemd` from `password-auth` and `system-auth`: with `systemd-logind` running it moves adopted sessions out of
the job into `user-<uid>.slice`. The role doesn't change `systemd-logind` itself.

With authselect the files in `/etc/pam.d` are generated, so the role changes the profile instead, and the change
survives `authselect apply-changes` by other plays:

* A custom profile is selected: the role removes `pam_systemd` from its `password-auth` and `system-auth`
  templates (symlinks to the base profile are replaced by copies) and applies the profile.
* A vendor profile (`sssd`, `local`, ...) is selected: the role first creates `custom/<slurm_authselect_profile>`
  from it (`--symlink-meta --symlink-pam`, default `slurm-adopt`) and selects it with the current features.
* authselect isn't used: the role edits `/etc/pam.d/password-auth` and `/etc/pam.d/system-auth` directly.

If other plays also manage a custom profile, set `slurm_authselect_profile` to its name, so that it doesn't matter
which runs first. Templates copied from the base profile no longer follow updates of the `authselect` package.
Local accounts skip `pam_slurm_adopt` through `pam_localuser` in the account stack; the role leaves that as is.

cgroup.conf
-----------

`slurm_cgroup_config` (default `{}`) sets `cgroup.conf` options. It is merged over `slurm_default_cgroup_config`,
which holds the role's defaults (`ConstrainCores`, `ConstrainRAMSpace`, `ConstrainDevices`, no swap,
`CgroupPlugin=autodetect`), and each key is written as `Key=value`. Booleans are written as `yes` or `no`; set a
key to `null` or `"omit"` to leave it out of the file.

Set `MinRAMSpace` (MiB) above the memory of a job's `slurmstepd` processes:

    slurm_cgroup_config:
      MinRAMSpace: 256

`MinRAMSpace` is the lower bound for the job and step `memory.max`; the Slurm default is 30 MiB. With Slurm 26.05
on cgroup v2 each `slurmstepd` uses about 75 MiB, and the batch and extern stepd are charged to the job's memory
cgroup. In a job with a smaller limit, e.g. `--mem=50M`, the cgroup OOM killer picks a stepd first despite its
`oom_score_adj` of -999. Without its stepds the job is never cleaned up: it ends as TIMEOUT and its remaining
processes stay on the node. `MinRAMSpace` only raises `memory.max`; the job's memory request, scheduling and
accounting don't change.

The controller serves `cgroup.conf` to the nodes in configless mode, so a change runs `scontrol reconfigure`. The
new values only apply to jobs that start afterwards.

Database data directory
-----------------------

`slurm_db_data_dir` (default: unset) sets the MariaDB data directory on the database host. If set, the role
installs the systemd drop-in `/etc/systemd/system/<slurm_db_service_name>.service.d/datadir-mount.conf` with
`RequiresMountsFor=<slurm_db_data_dir>` before MariaDB is installed and started. MariaDB then starts only after
the mount that holds the data directory, e.g. an NFS export, and not at all if that mount fails, instead of starting
on the empty mountpoint after a reboot. For a data directory on the root file system the drop-in adds nothing.

`slurm_db_service_name` (default `mariadb`) is the systemd unit of the database server. It names the drop-in
directory and is passed to `geerlingguy.mysql` as `mysql_daemon`.

Example Playbook
----------------

To deploy, create a playbook which looks like this:

    ---
    - hosts:
      - cluster_control
      - cluster_batch
      - cluster_db
      - cluster_login
      become: yes
      roles:
        - role: role-slurm
          role_slurm_enable:
            db: "{{ inventory_hostname in groups['cluster_db'] }}"
            control: "{{ inventory_hostname in groups['cluster_control'] }}"
            batch: "{{ inventory_hostname in groups['cluster_batch'] }}"
            slurmd: "{{ inventory_hostname in not in (grops['cluster_db'] + groups['cluster_control'])}}"
            runtime: true
          role_slurm_db_host: "{{ groups['cluster_db'] | first }}"
          role_slurm_control_host: "{{ groups['cluster_control'] | first }}"
          role_slurm_partitions:
            - name: "compute"
              flavor: "compute-A"
              num_nodes: 8
          role_slurm_cluster_name: cluster
          role_slurm_db_root_password: "test"
    ...

Example Inventory
-----------------

And an Ansible inventory as this:

    [cluster_login]
    cluster-login-0 ansible_host=10.60.253.40 ansible_user=centos

    [cluster_control]
    cluster-control-0 ansible_host=10.60.253.42 ansible_user=centos

    [cluster_db]
    cluster-db-0 ansible_host=10.60.253.41 ansible_user=centos

    [cluster_compute]
    cluster-compute-0 ansible_host=10.60.253.33 ansible_user=centos

    [cluster_db:children]
    cluster_db

    [cluster_control:children]
    cluster_control

    [cluster_batch:children]
    cluster_compute
