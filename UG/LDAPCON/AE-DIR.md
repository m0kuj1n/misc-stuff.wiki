#AE-DIR

Paranoid user management with OpenLDAP

web2ldap
python-ldap

Why?
* Infrastructure gets more complex
* Mixed/ relaxed admin roles (DevOps)
* Audit trail
  * Persistent IDs for all entities
  * never ever re-use IDs!
* Need-to-know principle
  * Limit views via ACLs
* AE-DIR- Authorized Entities Directory

OpenLDAP
web2ldap
Web app for passwords
Special CLI admin tools
LDAPS/TLS everywhere
sssd and sudo-ldap currently used as client components

Components: OpenLDAP
OpenLDAP 2.4.39+ with back-mdb
No rootpw!
Avoid system passwords: authz-regexp for SASL/EXTERNAL (client certs and LDAPI)
Heavy use of regex + set-based ACLs/constraints
Overlays used:
  * accesslog, lastbind
  * constraint, refint, unique, memberof
  * ppolicy, rwm, noopsrch
  
Components: Provider tools
HR data sync
Password self-service
Group update job
authz-regexp + SASL/EXTERNAL + LDAPI

Components:
web2ldap 1.2.x with customisation
LDIF and HTML templates
PLugin classes
Authorization done by slapd - no priv escalation
Supplemental sche for DIT structure rules

Roles
No anonymous/guest access!
AE admins may manage everything within ou=ae-dir and can read cn=monitr + cn=config
AE auditors read everything within ou=ae-dir
Zone admins may write anything within their zone
ZOne auditors read " " " " 
Setup admins may write aeHost/ aeService
Users can view their own entries

Requirements
RFC2307/2307bis compatibilty
sudo-ldap schema
SUpport common PAM/NSS clients
Constraints to avoid input errors
Common management metadata

Schema: aeObject
aeTicketId- JIRA/bigtracker ID
aeNotAfter and aeNotBefore- used to limit usage period (but not usable in OpenLDAP ACLs)
description
aeStatus
active (0), deactivated (1), archived (2), requested (3)

e.g. Apprentices/interns as rights arent removed when they move from one dept to another!

Schema: aeZone

aePerson (aeUser object(s) tied to aePerson object
based on inetOrgPerson and msPerson
mail
employeenumber
attribute uid disallowed to avoid clashes with aeUser object

aeUser
One or more aeUsers entries reference a single aePerson entry n:1 mapping
Immutable attributes: aePerson, uid, uidNumber
Primary group in gidNumber is constrained to 1 possible value
Never use local group IDs in gidNumber

  
  
  