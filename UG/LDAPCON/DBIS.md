# DBIS Directory-Based Information Services

Replacement for NIS and RFC2307

RFC 2307- late 90's, experimental
LDAP schema to represent information held in NIS
RFC 2307bis, few extra attributes, tidied things up 2002-2009 (draft)
RFC 4876, 2007

nss_ldap (PADL, Sun)
NSS doesnt support all maps in NIS
Sourceforge yp2ldap
2005/6 Solaris 10- nss-pam-ldapd

2010- merged 2 large NIS domains into AD
* Clashing UIDs and GIDs
* Duplicate configuration
* 10,000+ netgroup entries

2013- NIS-to-LDAP migration
* Case sensitivity
* Custom attributes/objectclasses

Approach- split RFC 2307 + 2307bis into separate documents
New name- DBIS
Mission
* Solve case-sensitivity problem
* Add enterprise features
* Mix schemas & clients
* Not allowed to redefine attributes/classes
* Thin NSS library/daemon
* nss_dbis / nss_ldap can work together
New IETF internet drafts
Reference implementation completed 2015

Features
* Configuration maps
(one part of DIT RFC2307, other part DBIS)
* Case-sensitive attributes e.g. en (exactName)
* Replacement objectclasses e.g. posixUserAccount
* Transformation rules
(stored in dbisTransAttr attributes)
* Overlays
* Netgroup constraints i.e. tailored views
* Netservices
  * Roles, permissions and services
  
dbisMapGecos (passwd maps)
Automout improvements
netgroupUser
  