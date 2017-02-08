# UK Federation / Shibboleth Meeting

## Intro- Josh
Using a more "devops" approach to development work.
Connecting Services- Traditional IAM
Connecting Sectors- Education, Government, Private Sector
Connecting Markets- Delivering new products + services, digital access to systems inc. commercial patners
Delivery platform

UKAMF
Shibboleth Internet2, JISC, SWITCH etc.
Cert Services - S/MIME for email signing
Assent - non-web SSO (eInfrastructure, HPC etc)

## Future of UK Federation- Rhys
UK Federation existed 12 years
1100 members
eduGAIN- International federation 33 countries + 10
Summer- major upgrade from 10yo Sun hardware
Pub facing running in Azure (latest RedHat)
Security-critical parts done in secure data-centre (Slough) using HSMs
ISO27001 compliant
Metadata tidying, making it more efficient
SAML1 + SAML2- encouraging stragglers who are still SAML1-only to move to SAML2
9 or 10 SAML1-only services
Find out who is still using SAML1- IdP operators
"Research + Scholarship" entity category (requires some personal data e.g. collaborative wikis, lower risk(?))
IdP end- single rule in attribute release for all entities with this tag
Support as of this week
"COCO" entity category (data protection code of conduct)
Incident Response- "certify"- requirement to access CERN e-infrastructure
Public Library pilot IdP hooked up to Lib Mgmt System
In progress- metadata distribution
Shib IdP- 1-1.5GB RAM
Shib SP- 6 mins to load metadata into memory(!)
MDQ service- configure MDQ endpoint in software- grabs snippet of metadata on-demand
mdq.ukfederation.org.uk
IdP/SP self-service portal (later this year)
RAPTOR upgrade
Cloud-based SSO e.g. Cloud IdPs/ ADFS

## Assent - Stefan
Moonshot + Assent
eduroam- RADIUS
eguGAIN- SAML
Assent- bit of both for non-web servcies (HPC/ SSH etc)
Now 2 years old
Usernames + passwords- single set (home institution) via federation
RADIUS (transport)
SAML (attributes)
GSSAPI (applications)
Supported platforms: Linux, Windows 7-10, Mac due end of February/March
Assent is not a fancy name for Moonshot but is the JISC Trust Router service
19 organisations
Diamond Light Source - case study
Openstack
FEDUSHARE- SAML ECP via GSSAPI + saml_ec mechanism
Challenges- Technology
Specific use cases
requires network + IDM teams to work together
Too heavyweight + only required for non-web auth
Production ready? Yes it is
Too complex- RADIUS courses

Still Need- credential delegation, better web access (GSSAPI over Javascript)

## Federations- Nicole Harris
REFEDS Coordinator
Define global standards for federations
REFEDs- standards organisation
eduGAIN- interfederation service
12183 entities in 48 federations
3487 IdPs
8685 SPs

What do users want- a lot!
Implement Res + Scholarship category
Upgrade software
Stop using SAML1
Join eduGAIN
Improve discovery
Follow Code of Conduct

Baseline + Res & Scholarship, Code of Conduct, Sirtfi (Cirtify/IRT), MFA

Multi-factor authentication

133 R&S SPs
218 R&S IdPs
in 19 federations
REFEDs guide to release attributes + the law
Can I release attributes
Consent- *unambiguous* consent from user
Contractual
Legal Obligation- Processing is necessary for compliance
Step 7- Opt-out of services
REFEDS wiki

## Attribute release, Granular control + licensing issues - Alex + Steve
Central Discovery Service
SAML1- CDS using WAYF protocol,
SAML2- SPs can request attrs from third-party source
Help Sys Librarians/IT set up IdPs + SPs
RequestedAttributes- says which attributes service requires within SP metadata
cant use with both SAML1 +SAML2
Licensing- Partner Institution
Refining EpSA- SP should make authz decision based on attrs supplied by IdP
SPs responsible for their own authz decisions 
SPs charging for federation- bad
alumni access
uk-federation-disuss
uk-federation-announce
jisc-shibboleth
lis-eresources
edugain connectivity check
https://technical.edugain.org
MFA/ Shibboleth upgrading/ NISO/ Publisher
LinOTP
Shib 3.3 has more MFA support
Rhys setting up Dev IdP with MFA
v2->v3 upgrade
Fresh install route
Testing- register additional entity in Federation
Consent- Tailor/disable consent module
blacklist EPTID, EPSA so only shows up for external services + personally identifiable information
Certificates- v2 only 1 certificate for signing, enc + backchannel
Single Logout- better in v3
attribute resolver syntax has changed
Load-testing JMeter
Discovery- open vs WAYFless URLs
Level playing field









