Deploying Kubernetes

Not straightforward
Multiple interacting components
Dependencies
No easy way to parameterise the manifests

Goal to have simple install like  e.g. apt-get install
Solution- cloud-native package manager
Lets call it Helm
* Single command application install
Templacete based confugurationof manifests
Reproducable installations
Ecosystem of searchable + shareable packages
Signing and verifying package integrity

Helm terms: Chart- a set that defines a complete application
            Config- set of configuration parameters for a given chart
            Release - Configured + released instance of a Helm Chart
            
Client side- Helm CLI
Server side- "tiller"

Build chart locally then push to repo
Helm PLugins
located in ~helm/plugins
Plugin.yaml has metadata
