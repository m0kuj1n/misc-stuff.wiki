# Samba 4

OpenLDAP backend for Samba4

# Samba 4
Combines Samba file sharing with fully AD compatible Domain Controller
Can be a standalone Domain Controller
Join existing AD domain as member server
Management via samba-tool or Microsoft RSAT
Released in 2013 after 10 yrs development
Deployed by small-mid sized companies
Functionality as separate modules
wiki.samba.org- pages of joy!
MS-AD tech spec
Samba 4 functionality
LDAP- own LDAP server, fully comptabile with AD LDAP and AD schema
Kerberos KDC- Heimdall but now work for MIT KRB
DNS- internal DNS (LDAP backend), BIND
RPC protocols:
* Security Account Manager (SAMR)
* Local Sec Authority (LSAR)
* DFSR - under development
* DRSR- Directory Replication Service- implements MMR

tdb (trivial backend) default
LDB similar to LDAP overlays
Problems with TDB
* Scalability: 32-bit, 4GB limit on database
  *  WOrk on 64-bit not progressing
* Performance Intitial build load of 350K users takes more than 6 hrs
* Proof-of-concept MDB backend, didn't improve performance much (surprisingly)
Samba provisioning scripts create slapd.conf
Only basic partitions, no new partitions can be added
Script create schema definition file
Legacy OpenLDAP backend declared dead 2010/11
Samba/ LDAP/ OpenLDAP schema clashes
New backend- LDAP traffic should be handled by OpenLDAP
Move LDB modules to OpenLDAP where needed
RPC + other protocols still handled by Damba
Relieve Samba of it's LDAP services
Samba modules interconnected
Sometimes RPC traffic initiated from inside a module
Alleviate load by code reuse
Samba libraries in OpenLDAP
Libclisecurity
libsamba_schema
libld, libtalloc
Security Token- list of SIDS

Next Steps
Proper partition creation
Reduce reliance on Samba libraries
Incorporate schema data in OpenLDAP
Finish porting LDB stack




  
  
  