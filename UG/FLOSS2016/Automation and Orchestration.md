# Architecture Automation
Matt Trout

Number of customers- early stage startups
Lots of technical debt (but this is better than running out of money/customers)
Product market fit
How do you fix it without breaking it and add value/features?
That one service you forgot about is likely to be your SPoF!
Documentation- is it actually up-to-date/correct
Ask the system (dpkg/rpm can tell you)
Ask the OS
Custom code? (often not packaged)
Repositories- "locate .git"
.git/config or git-remote -v
Dist::Surveyor
finds perl modules and cross-references dependencies
checksums which will find local patches/hacks
Run ps -ax evry 5 mins for 24 hours to find all binaries running
Also lsof, netstat etc
JSON::Diffable into git repo
Metaphors actually a useful skill- communicating with techs AND managers
Missing security fixes- compromised systems?
Firewalls arent just for security- also good way of finding dependencies
Use pull-based automation (e.g. puppet, chef etc)
For simple stuff they're largely equivalnet
Not ansible!
Use  templating system/ toolkit
Don't try to be too clever!

Step 0- eliminate any IP-based config
Is DNS a mess?
rsync /etc/hosts (ewww!)
Backup everything
Step 2- Build new machines and restore data from backups onto them
Step 3- Migration
Always have a back-out strategy
If it catches fire, back out
Boring == good
Keep it simple. keep it stupid