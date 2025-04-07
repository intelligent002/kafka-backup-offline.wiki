Controlled procedures help ensure Kafka data integrity and smooth operation. This tool supports the following high-level routines:

---

## 💾 Backup the Cluster

A safe full backup of the cluster includes the following workflow:

1. **Rotation of Old Backups**
   - Apply the retention policy (default: is 365 days for configs/certificates/credentials and 30 days for data)
   - Delete oldest backups unless pinned

2. **Live Component Backup** *(while Kafka is still running)*
   - Configs, credentials, certificates

3. **Stop Kafka Containers**
   - Follows controlled shutdown order (starting from the end of the cluster, one by one)

4. **Data Backup**
   - Archive Kafka logs from each broker node
   - Transfer to node-0 and consolidate as a zip-of-zips

5. **Start Kafka Containers**
   - Follows controlled startup order (starting from the first node in the cluster, one by one)

You can trigger a backup via CLI or GUI:

```
bash
./kafka-backup-offline.sh cluster_backup
```

## 🔁 Rebooting the Cluster

To safely reboot the entire Kafka cluster:

1. **OS Reboot All Cluster Machines**
   - Reboot every node involved in the cluster (management, controllers, brokers, etc.)
   - Example using Ansible:
     ```bash
     /data/KBO/kafka-backup-offline.sh cluster_reboot
     ```

2. **Kafka Autostart**
   - Kafka containers will restart automatically based on configuration of restart=always.
   - This assumes either:
     - Containers are managed by a service (e.g., systemd, restart=always)
     - Or restarted via orchestration (e.g., cron, Ansible, or Docker Compose with restart policy)
