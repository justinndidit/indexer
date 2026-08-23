# Indexer Consumer
Consumes raw transactions from the `Indexer producer`, decodes the logs, persist to Database. Also,
handles reorg rollback in the event that a block is invalidated.
