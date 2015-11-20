# WiredTiger Backend OpenLDAP

back-wt
WiredTiger database
Difference between back-wt and back-bdb
Embedded database, high performance, high scalability
Next gen of back-bdb?
Lock-free
fsync is slow, trade-off between performance and durability
* in-memory txn log- fastest, no durablility
* write txn log file, no sync
* write txn log file, sync every commit

New benchmark tool- lb
SLAMD is dead
Command-line interface
Written in Go
Benchmark env:
12-core system 
No RAID card
SAS disk
Better results with SSD
BIND- bottleneck is CPU
back-wt and back-mdb no 
OpenLDAP test cases- 54/65 succeed
Future tasks
Hot-backup (can't slapcat running db)
aliase and glue entry





  
  
  