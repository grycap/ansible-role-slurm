[![License](https://img.shields.io/badge/license-Apache%202-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![CI](https://github.com/grycap/ansible-role-slurm/actions/workflows/main.yaml/badge.svg)](https://github.com/grycap/ansible-role-slurm/actions/workflows/main.yaml)

SLURM cluster Role
=======================

Install [SLURM cluster](http://slurm.schedmd.com/).

Role Variables
--------------

The variables that can be passed to this role and a brief description about them are as follows.

	# SLURM version to install (in case of RH systems)
	slurm_version: 26.11.0
	# List of servers to download the slurm code
	slurm_mirrors: [ "https://grycap.github.io/package-repos/src/", "https://download.schedmd.com/slurm/" ]
	# Type of node to install: front or wn
	slurm_type_of_node: front
	# Name of the SLURM server
	slurm_server_name: slurmserver
	# IP address of the SLURM server
	slurm_server_ip: 127.0.0.1
	# List of the IPs of the WNs
	slurm_wn_ips: []
	# GRES specification for the WN
	slurm_wn_gres: ""
	# GRES types specification for the WN
	slurm_wn_gres_tpes: ""
	# GRES conf data file
	slurm_wn_gres_conf: ""
	# Default user for ssh and slurm management
	slurm_user: slurm
	slurm_user_id: 5001
	# Templates files
	templates: ""
	# Number of Maximun nodes
	max_number_of_nodes: 1
	# Prefix applied to the cluster nodes
	slurm_vnode_prefix: wn
	# Default PartitionName
	slurm_partition_name: debug
	# Install the Slurm DBD
	slurm_dbd: false
	mysql_root_password: r00t+Pass
	slurm_dbd_db_name: slurm_acct_db
	slurm_dbd_db_user: slurm
	slurm_dbd_db_password: slurmDBpass
	slurm_dbd_plugin_dir: /usr/lib/x86_64-linux-gnu/slurm/
	slurm_dbd_conf_options:
	AccountingStorageType: accounting_storage/slurmdbd
	AccountingStorageHost: slurmserver
	AccountingStorageUser: slurm
	# SLURM default configuration options
	slurm_default_conf_options:
	AuthType: auth/munge
	CryptoType: crypto/munge
	FirstJobId: 1
	JobRequeue: 0
	JobSubmitPlugins: all_partitions
	ProctrackType: proctrack/pgid
	ReturnToService: 2
	SlurmctldPidFile: /var/run/slurm/slurmctld.pid
	SlurmctldPort: 6817
	SlurmdPidFile: /var/run/slurm/slurm.pid
	SlurmdPort: 6818
	SlurmdSpoolDir: /var/spool/slurm
	SlurmUser: "{{ slurm_user }}"
	StateSaveLocation: /var/slurm/checkpoint
	SwitchType: switch/none
	TaskPlugin: task/affinity
	InactiveLimit: 0
	KillWait: 30
	MessageTimeout: 30
	MinJobAge: 300
	SlurmctldTimeout: 30
	SlurmdTimeout: 40
	Waittime: 0
	SchedulerType: sched/backfill
	SelectType: select/cons_tres
	AccountingStorageType: accounting_storage/none
	ClusterName: cluster
	JobCompType: jobcomp/none
	JobAcctGatherFrequency: 30
	JobAcctGatherType: jobacct_gather/none
	SlurmctldDebug: debug5
	SlurmctldLogFile: /var/log/slurm/slurmctld.log
	SlurmdDebug: debug5
	SlurmdLogFile: /var/log/slurm/slurmd.log
	# SLURM user configuration options
	slurm_conf_options: {}
	# SLURM configuration options for cgroup
	slurm_cgroup_conf_options:
	CgroupPlugin: cgroup/v1
	# Add extra nodes to the /etc/hosts (elastic version)
	add_extra_hosts: true


Example Playbook
----------------

This an example of how to install a SLURM cluster:
```
  - hosts: server
  roles:
  - { role: 'grycap.slurm', slurm_type_of_node: 'front', slurm_server_ip: '{{ansible_default_ipv4}}', slurm_wn_ips: "{{ groups['wns']|map('extract', hostvars, 'ansible_default_ipv4')|list }}" }
```
```
  - hosts: wns
  roles:
  - { role: 'grycap.slurm', slurm_type_of_node: 'wn', slurm_server_ip: "{{hostvars['server']['ansible_default_ipv4']}}" }
```
Contributing to the role
========================
In order to keep the code clean, pushing changes to the master branch has been disabled. If you want to contribute, you have to create a branch, upload your changes and then create a pull request.  
Thanks
