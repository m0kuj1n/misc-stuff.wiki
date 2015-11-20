# Zenoss training

* Dashboard
* Events and Triggers- alarms
* Old Zenoss - New Zenoss migration
* Bolt-ons etc.. after that.

New Zenoss is very different from old one..

New Zenoss is distributed rather than monolithic

Was running Zenoss core (free version) from 2009/10
Now running Enterprise version on new hardware, distributed across 3 boxes.

Event collection split between zen-collector and zen-analytics (graphs, stats)

Zen-packs- extra monitoring from Zenoss/ community or write your own.

Out of the box:
* SNMP
* SSH
* on Windows used to use WMI, now uses WinRM.

Mostly using SNMP protocol.

1st thing- ping every minute
SNMP every 5 mins -heartbeat/ filesystem (warning/ critical thresholds)

User rights/ delegation

Different device classes down the LHS

Groups and Systems

Groups used to divide up estate into depts.
A device can exist in multiple groups and multiple systems.
Systems - Prod, Test, Dev

Filtering events:

Can use boolean operators thus:

!!zone || threshold||Windowsev in summary

Doesn't work for "Groups" column in Events view.

No logical "AND' operator.

# Events

Monitoring Templates

Can have a command template
* Nagios-format shell script
* Python
* Perl
* C etc...

Triggers
* Triggers
* Notifications

Zenoss on Github- formatted email message from Zenoss.

Maintenance WIndows-

Adhoc and scheduled

# Bug reporting

Zenoss community JIRA
also 4 or 5 of us have access to Zenoss Customer JIRA and can submit bugs.

# Reports

Device Reports

Uses American format dates

Zen Analytics


# Reports

