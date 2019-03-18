The GraphSense transformation pipeline reads raw block data, which is ingested into Cassandra by the graphsense-blocksci component, and computes de-normalized views, which are again stored in Cassandra.

This is a documentation of all generated output tables and fields.

# summary_statistics

Provides summary statistics for a computed currency-specific dataset.

- **no_blocks**: number of processed blocks
- **no_address_relations**: number of address relations
- **no_addresses**: total number of distinct addresses
- **no_clusters**: number of computed clusters (with > 1 addresses)
- **no_transactions**: number of transactions
- **timestamp**: timestamp of latest block considered in dataset

# address

Provides summary statistics for a given cryptocurrency address.