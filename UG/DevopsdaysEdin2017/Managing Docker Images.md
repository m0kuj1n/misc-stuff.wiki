Providing and Supporting Docker Images

Elastic Infrastructure/Developer Advocate
Docker- Worlds most heavily funded college project
DockerHub- "Official"
docker pull elasticsearch
Provided by Docker (not elastic)
Custom registry
docker.elastic.co
Motivation:
Download statistics
Speed + reliability
What versions/products are popular? Regional variations?
Problems-
Broken tooling (reliance on Dockerhub)
Automated Builds,
Kinematic,
China (Great firewall, dockerhub)
Base Images
Elasticsearch - Alpine
Kibana/Beats/Logstash- Ubuntu

2 different base images
Common base image in 5.4+ Centos 7
Similar setup
Shared layers
JVM images large anyway
Bugs

Elastic base image bigger compared to Alpine, others that were Ubuntu based much the same.
Cluster stateful, upgraded once every 2-3 months.

Multiple flavours in 6.0+
Basic, OSS, Platinum Trial (X-pack)

Multiple Base images?
Windows?!
No:latest
(Don't run latest in production?)
Latest = zombie idea, idea that should have been killed but keeps shambling along
Run Elasticsearch as root == bad?
In docker people want to run it as root!
Cockroach idea i.e. keeps on coming back

Bootstrap Checks here t ostay e.g. checking JVM version
In production X-pack requires certificates

Support
Those who do not understand UNIX are condemned to reinvent it, poorly.
Don't mute the bind mounted local directory
Combining 2 complex systems to get chaos + despair
Docker is a leaky abstraction (esp with file systems)
Orchestration- Kubernets/ Mesos/ Nomad
No orchestration (yet)
Testing images against orchestration
Cloud Enterprise


