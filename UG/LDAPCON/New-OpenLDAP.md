# What's new in OpenLDAP

3 Core team

## Recent releases

2.4 winding down
Feature frozen, bugfix only
4 releases in last 2 years

Features in 2.5
Multiple threadpool queues
streamlined writes
offline slapmodify/delete

Threadpool- reduce lock contention on multi-cpu processors
not much visible impact on back-bdb/hdb (own locking overheads)
25% boost with back-mdb

Streamlined write waiters
allows higher throughput in presence of slow clients + heavy users

Offline tools- essential for edittting cn=config when slapd not running (or not able to run)

LDAP transactions
completed for back-bdb,hdb +mdb
SUpport in back-ldap exposes req. for 2-phase commit
Syncrepl lazy commit (name from Active Directory!) -optimise for syncrepl refresh
non-blocking TLS handshake + SASL interactive bind
SASL channel binding support (OpenSSL, GnuTLS but no Mozilla NSS)
Elliptic Curve support for OpenSSL
New backends (WiredTiger, asyncmeta)
New modules TOTOP,Authzid (return identity you bound as), vc (verify credentials), adremap, usn
64-bit Index hashes
LDIF parsing API in libldap
Disable flag for DBs and overlays (as you cant comment or delete things in cn=config!)
High resolution timestamps (microseconds) - we actually need finer-grained than this
Work-in-progress
Faster stats/syslog
rsyslogd/syslog-ng are major CPU hogs
use our own single-purpose syslogd
logstash also nowhere near fast enough
Large attribute rework in back-mdb
Entries currently monolithic, groups with lots of members very slow to modify
Brack out attributes with large numbers of values to their own separate B+ tree
Distributed transactions (back-ldap, back-meta etc) need 2-phase commit
Other LMDB enhancements
Incremental backup
headerless overflow pages - move into leaf metadata
raw partition support- we want a filesystem that does nothing (or no filesystem at all!)
optional write-ahead logging (code donated from VMware, 30x faster sync writes)
optional support for DBs >2GB on 32-bit
Ceph looking at LMDB





  
  