#  Configuration Manegement- Containers
# Stephen Grier - UCL
@segfault5

Config Mgmt + Containerisation
Principally Puppet
Config Mgmt gives us:
Automation
Reproducability
Reliability
Infrastucture as code?
Containerisation- not a new idea
Can use chroot as a starting point
Containers more like chroot than VM- process isolation
Resource limit, prioritisation of processes, accounting
LXC- used control groups + namespaces to provide fully-fledged containers
No tooling
Docker adds toolset for running + managing to Linux Containers
Portable + self-contained
Apps can be doplyed quickly from a pre-baked image
Docker recently added image signing
Traditional Config Mgmt converges towards declared state
Containers are the unit of deployment, not typically config managed
How do we build container images? Manually?
Define images with dockerfiles
Can derive images from other images.
Do we still need Config Mgmt?
Still need to manage host
Possibly not if host is CoreOS (can use etcd to get config over network) or RH Atomic
Managing Docker with Puppet
garethr-docker module
Can define containers in hiera
CM tools can provide a nice way of declaring state of an image
Run puppet apply from a dockerfile
Use puppet to declare config within the dockerfile
Docker won't rebuild image unless things have changed
Use Jenkins to build image
Can also run config mgmt tool at docker runtime via docker run
Declaring desired state still very relevant
						