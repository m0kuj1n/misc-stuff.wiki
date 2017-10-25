Microservices deployment techniques- Adrian Mouat

All literature but not a lot of hard code

Bespoke, internal systems
Microservices still new
Kubernetes as the platform
Default platform for running containers in production
Supported by DC/OS and Docker
starting to see higher level tooling emerge
Also Docker Swarm, Mesos
Ideal deploymenet
Zero downtime
no dropped traffic
control over speed, which users see which version of code
status of rollout (errors, response times),
Easy roll back
Automatic
Fearless(?)- confidence in pushing out features
Horses fo courses
Different strategies in different circumstances
Different tolerance for errors
Amount of testing
Rollout speed
Cost of deployments (different techniques req. different infrastructure)

Kubernetes Defaults
2 deployment strategies
1. Recreate- delete running instances + spin up new ones- implies downtime
2. Ramped deployment- progressive rollout (bit by bit)
Requires backwards compatibility between 2 versions of code + requires services to shut down cleanly
Healthchecks- Readiness + Liveness
Drawbacks
Rollout/rollback takes time (esp if long startup time for service)
Blue/Green deployments
Current version is blue
Spin up new "green" version
Separate and parallel
Test green version
Flip switch when happy
Instant rollback
Requires much more resources + more heavyweight
No control over traffice + speed
How do you replicate data? Database is outside + shared between blue + green
Not actually supported by kubernetes out the box
Use labels + selectors?
2 namespaces + loadbalancer?

Canaries- deploy new version to subset of user
Monitor performance
Rollout if happy
Advantages- avoid breaking changes for everyone
Chance to carefully monitor metrics
Requires intelligent loadbalancer (HAproxy)
More work to rollout
SLow rollout but fast rollback

Kubernetes poor-man's canary
Start a rollout
Pause deployment
Monitor effect
Resume rollout or undo
Handy in a pinch, manual, limited control

Kubernetes Permacanary
Blog by bitmovin
Multiple deployments including permanent canaries
HAProxy routes 5% to canary

A/B Testing
2 versions in parallel, choose version based on stats
Implement with canaries or feature flags
Shadowing- both code paths *executed* but only old version output

Related concerns
API versioning
Databases
Deployment state
Monitoring
Testing-in-production vs staging

Future
More tooling building on top of Kubernetes
Primarily service meshes: Istio, linkerd
Sidecar containers providing intelligent routing
Out the box support for canaries, blue-green
Better monitoring + observability
