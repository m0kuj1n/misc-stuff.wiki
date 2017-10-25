Engineering Continuous Delivery Pipeline

Describe how we engineered our CD pipeline into multiple Kubernetes environments
Current Delivery Processes (bad)

Getting big picture is bhard
Incomplete or non-existent documentation
One size doesnt' fit all
No post-deployment visibility

Getting the big picture: GitOps- Git is the single source of truth
Split out environments from manifests

Documentation is:
In one obvious place
Peer reviewed
Concise, but with lots of examples
Updated regularly
A reference guild for best practice
Avoid duplicating upstream documentation
Manifest repo

Ground Rules

Did it work?
Monitoring
Automated slack integrations when pipelines start/stop
doc links to own dashbourds
end-to-end tests to highlight where apps could be affected by kubernetes issues.
Access:
Read-only
Developer access
Admin access

Workflow- branch from master hotfix/bugname
Validation-apply manifest against fake environment
Tidying up:
What's currently on the cluster is master branch
Add = new merge request
Rollback = revert
Delete = ??
Test Pipeline

What's next?