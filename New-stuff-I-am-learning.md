1. xCat

* https://xcat-docs.readthedocs.io/en/stable/  
* https://github.com/xcat2/xcat-core?tab=readme-ov-file

Installation :https://xcat.org/download.html 


| Term       | Category | Meaning                                      | Use Case                  |
|------------|----------|----------------------------------------------|---------------------------|
| AMD        | CPU      | Competes with Intel; EPYC CPUs used in HBv2  | Multicore compute, HPC    |
| Intel      | CPU      | Xeon CPUs for servers                        | General-purpose compute   |
| CentOS     | OS       | RHEL-based Linux distro                      | Server OS, HPC clusters   |
| RDMA       | Network  | Fast memory access between nodes             | HPC, AI                   |
| InfiniBand | Network  | High-speed, low-latency interconnect         | MPI workloads, HPC        |
| HPC        | Concept  | Intensive computation workloads              | Simulation, modeling      |
| MPI        | Protocol | Node-to-node communication standard          | Parallel computing        |

## 🖥️ Server Roles and Example Hostnames

| **Server Role**         | **Purpose**                                                              | **Example Hostname**         |
|-------------------------|---------------------------------------------------------------------------|------------------------------|
| Login Node              | SSH access point for users to interact with the cluster.                 | `a2lg` (`a2-login`)          |
| NIS Server              | Manages user accounts and credentials centrally.                         | `a2ni` (`a2-nis`)            |
| LDAP Server             | Directory service for user/group/account info.                           | `a2ld` (`a2-ldap`)           |
| SSSD Client             | Authenticates users via LDAP/AD with caching.                            | `a2lg`, `a2c01`, etc.        |
| Compute Node            | Runs jobs submitted from login/head node.                                | `a2c01`, `a2c02`             |
| NFS Server              | Shares `/home`, `/apps`, or scratch directories.                         | `a2fs` (`a2-fileserver`)     |
| PXE Boot Server         | Deploys OS to nodes over the network.                                    | `a2pxe`                      |
| xCAT Management Node    | Manages provisioning, booting, imaging, power control of nodes.          | `a2mn`                       |
| Slurm Controller        | Central job scheduler for HPC workloads.                                 | `a2sch`                      |
| Monitoring Server       | Collects metrics (Prometheus, Grafana, etc).                             | `a2mon`                      |
| DNS Server              | Resolves internal hostnames.                                             | `a2dns`                      |
| DHCP Server             | Assigns IPs to PXE boot clients or dynamic nodes.                        | `a2dhcp`                     |
| License Server          | Manages floating licenses (e.g., MATLAB, ANSYS).                         | `a2lic`                      |
| PostgreSQL Server       | Provides database service for apps, user logs, or monitoring data.       | `a2pg` (`a2-postgres`)       |

![image](https://github.com/user-attachments/assets/ccec3717-ec2a-46d1-b972-d6a1e7d5702b)


