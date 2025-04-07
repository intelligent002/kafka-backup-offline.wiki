# Cluster Procedures

## Startup Sequence

1. Start Controllers (first to last)
2. Start Brokers (first to last)

## Shutdown Sequence

1. Stop Brokers (last to first)
2. Stop Controllers (last to first)

These sequences protect data and prevent partition inconsistencies.
