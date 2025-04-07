# Cluster Deployment Options

Below is a comparative overview of Kafka deployment strategies across different environments.

| **Aspect**                  | **Cloud-Managed Services**   | **Kubernetes**                  | **Docker in VMs**      | **Binary in VMs**     | **Binary on Bare Metal**           | **Docker Compose**                   |
|-----------------------------|------------------------------|---------------------------------|------------------------|-----------------------|------------------------------------|--------------------------------------|
| **Overall Rating**          | ⭐⭐⭐⭐⭐                        | ⭐⭐⭐⭐⭐	                          | ⭐⭐⭐⭐                   | 	⭐⭐⭐	                 | ⭐⭐	                                | ⭐⭐                                   |
| **Definition**              | Fully managed Kafka services | Kafka operator<br>in Kubernetes | Kafka in docker in VMs | Kafka binaries in VMs | Kafka binaries on physical servers | Kafka in containers on single docker |
| **Performance**             | ★★★★★<br>Excellent           | ★★★★<br>Good                    | ★★★★<br>Good           | ★★★★<br>Good          | ★★★★★<br>Excellent                 | ★★<br>Poor                           |
| **Performance Overhead**    | ★★★★★<br>Minimal             | ★★★<br>Medium                   | ★★★<br>Medium          | ★★★★<br>Moderate      | ★★★★★<br>None                      | ★★<br>High                           |
| **Operational Overhead**    | ★★★★★<br>Minimal             | ★★★★<br>Moderate                | ★★★<br>Medium          | ★★<br>High            | ★<br>Very High                     | ★★<br>High                           |
| **Operational Confidence**  | ★★★★★<br>High                | ★★★★<br>Good                    | ★★★★<br>Good           | ★★★<br>Moderate       | ★★<br>Low                          | ★★<br>Low                            |
| **Resource Isolation**      | ★★★★★<br>Strong              | ★★★★<br>Good                    | ★★★★<br>Good           | ★★★★<br>Good          | ★★★★★<br>Strong                    | ★<br>Very Weak                       |
| **Updates**                 | ★★★★★<br>Fully Automatic     | ★★★★<br>Helm or Operators       | ★★★<br>Docker images   | ★★<br>Manual          | ★<br>Manual                        | ★★★<br>Docker images                 |
| **Backup**                  | ★★★★★<br>Fully Automatic     | ★★<br>Requires tooling          | ★★<br>Manual           | ★★<br>Manual          | ★<br>Manual                        | ★<br>Manual                          |
| **Recovery**                | ★★★★<br>On demand            | ★★<br>Requires tooling          | ★★<br>Manual           | ★★<br>Manual          | ★<br>Manual                        | ★<br>Manual                          |
| **Scaling**                 | ★★★★★<br>Auto-scales         | ★★★★<br>Good                    | ★★★<br>Moderate        | ★★★<br>Moderate       | ★★<br>Poor                         | ★<br>Very Poor                       |
| **Flexibility**             | ★★★★<br>Good                 | ★★★★★<br>Excellent              | ★★★★<br>Good           | ★★<br>Poor            | ★★<br>Poor                         | ★★<br>Poor                           |
| **Automation**              | ★★★★★<br>Excellent           | ★★★★★<br>Excellent              | ★★★<br>Moderate        | ★★<br>Poor            | ★★<br>Poor                         | ★★<br>Poor                           |
| **Modern DevOps Practices** | ★★★★★<br>Excellent           | ★★★★★<br>Excellent              | ★★★<br>Moderate        | ★★<br>Poor            | ★<br>Very Poor                     | ★★<br>Poor                           |

If a cloud-managed service is not a viable option; and you prefer to avoid Kubernetes; your next best choice is to use
**virtual machines (VMs) and Docker inside them.**