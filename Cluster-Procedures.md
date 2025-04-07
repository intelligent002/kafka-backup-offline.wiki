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