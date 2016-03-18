# Ansible and GIT
 Paul Waring
 
 @pwaring
 
 Git hooks
 
 Old skool- difficult to keep 10+ servers in-sync (same config, packages etc)
 Boring, repetitive, error-prone
 But computers are good at boring repetitive taks!
 Write playbook/manifest + let software do the rest
 
 ## Ansible
 One of several options
 Free and Open Source- GPLv3
 Developed by community + Ansible Inc
 Bought by RedHat
 
 ALternatives:
 CFEngine (fallen by wayside)
 Puppet, Chef (grounded in Ruby)
 SaltStack
 
 ## Why ANsible?
 Minimal deps: SSH and Python 2
 No agents/daemons
 Linux, BSD, OS X, Windows
 
 Scales up and down
 e.g. Puppet a lot of work for only 1, 2,.. machines
 But no killer features
 
 Inventory FIle- list of managed nodes
 Override globals on per-node basis
 Group similar nodes e.g. web servers
 
 Modules- abstract functionality e.g. user mode to create accounts
 Core, Extras and Third Party
 Extra modules not guaranteed to remain available.
 If popular may be promoted to Core
 Most third-part modules on Github
 Playbooks- list of tasks
 Imperative (do this then this) rather than declarative (I want my server to look like X)(Puppet)
 Can be idempotent(?)
 Written in YAML
 
 
 Handlers- if a task makes a change, run the handler
 
 ## GIT
 Written for Linux kernel development
 Alternatives - Mercurial (Mozilla), GNU Bazaar (Ubuntu)
 Git has wone the DVCS war
 Can rollback/undo changes
 View full history
 Branching is cheap/easy
 
 Pre-commit script/hook
 standard bash script with ansible commands embedded
 
 Post-commit hook
 set ansible configuration + inventory (hosts) file via env variable
 Vault for encrpyting password (Hashicorp)
 Foreman- management console