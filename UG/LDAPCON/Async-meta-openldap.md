# Async meta backend

Asynchronous meta backend

slapd-meta ldap-proxy backend, can proxy to multiple targets, aggregate results and present to client
as if coming from a single server

Uses one thread per operation.

Problem- while all threads are busy frontend server becomes unresponsive

Solution- separate the send of the proxied operation from receiving results (go async)
Threads- sender, reader, timeout

async meta vs standard meta benchmarks
Increasing number of threads doesn't change performance
No guarantee it will work with existing overlays
Make sure callbacks are dynmically allocated






  
  
  