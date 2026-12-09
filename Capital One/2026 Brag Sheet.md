## January
- My work on persisted queries has been used as baseline for other services and teams 
	- Estates (Slash-N)
	- Collector (Starlink)
	- Canada Bankruptcy (Rescue Mission)
- Analyzed Phone Type modernization impact on omega services 
- Prod Incident: 401s in BK Secured Card Process
- DPI Shadow Mode Removal LOE Design Doc


PR’s Created
- Maintenance Service PR #1863: Onboard to DPI Persisted Queries
- DPI Persisted Queries PR #327: Additional Queries to Bankruptcy and Media Delivery Services
- DPI Persisted Queries PR #436: Created New Maintenance Service Customer Info Query v2
- DPI Persisted Queries PR #437: Upgrade Shared Gql Adapter Customer Info Query to CIS v8
- Maintenance Service PR #1894: Customer Core Phone Modernization/ETB 2163 Compliance
- CR Shared GQL Adapter PR #186: ETB 2163 - Phone Modernization Updates - Upgrade to CISv8 Attributes

PR’s Reviewed
- Sales Service PR #2211: Onboard DPI Persisted Queries
- Letter Service PR #1036: Onboard DPI Persisted Queries
- Media Delivery Service PR #1513: DPI Adapter Integration
- Sales Service PR #2224: DPI Updates for ETB 2163

## February
PR’s Reviewed
- CR Shared GQL Adapter PR #196: Add Nee Attribute - postedDate
- Letter Service PR #1059: Update DPI Address comparison logic to validate all attributes
- CR Shared GQL Adapter PR #168: Add New Get Journal Endpoint
- CR Shared GQL Adapter PR #198: Add Financial Info Endpoint - General Ledger Service 

## March
Prod Ascent DB cloning and provisioning
- Created COs for DB Creation, Cloud Sentry Onboarding, and Security Group creation
Automated Reclone design work

PR's Created
- OneCloud Omega Recoveries PR #17: Ascent Beta SG's
- OneCloud Collab Recoveries PR #18: Ascent Beta SG's
- Omega Data Ingestion PR #1058: Add Ascent Characteristics and Strategy tables to prod config
- OneCloud Omega Recoveries PR #18: Connect Prod Ascent SG's

PR's Reviewed
- Sales Service PR #2248: Ascent Beta de-merge from BAU
- CR Shared GQL Adapter PR #208: Ad Bucket Balances
- CR Shared GQL Adapter PR #215: General Ledger/Financial Info Changes

## April
- Identified Sales Service QA DB issue regarding ownership permissions which caught 125 tables in prod also having the same problem
- Crashed on SG deployment work to get ALB egress rules deployed
- Production scopes for Exchange process
- Identified Transaction Category query pattern didn't exist in MC

PR's Created
- Ascent Sales Service PR #10: DPI Integration
- DB Clone Plugin PR #1: Initial Commit
- DB Clone Plugin PR #2: Spec Definition
- OneCloud Omega Recoveries PR #19: Ascent Beta SG's Prod ALB Egress rule changes
- OneCloud Collab Recoveries PR #20: Ascent Beta SG's ALB Egress rule changes for all environments

PR's Reviewed
- Ascent Sales Service PR $42: Ascent v0 Linter Guardrails
- GemDQ Windsurf Workflows PR #1: Exclude common false positives and add example files
- Ascent Maintenance Service PR #10: Omega sync

## May
- Connected Prod Exchange API’s and Streams to Sales Service
- Deployed Sales Service v1 to production

PR’s Created
- CR-Ascent-Windsurf-Artifacts PR #65: Added skill to remove shadow mode
- DB Clone Plugin PR #3: Reclone Orchestration
- Ascent Sales Service PR #74: Omega Sync

PR’s Reviewed
- Ascent Bankruptcy Service PR #53: Remove GraphQL Validator
- Omega Data Ingestion PR #1078: Add Ascent Estates Schemas
- Ascent Maintenance Service PR #70: Modern Core Streams Integration
- Ascent Maintenance Service PR #84: Repoint API endpoints to Ascent services
- Ascent Estates Service PR #97: Omega sync
- Ascent Maintenance Service PR #10 Omega sync
- Ascent Judgement Service PR #69: Updating security groups 

## June
GemDQ Sales discrepancies set up - S1, S2, and S3

PR’s Created
- Ascent Sales Service PR #103: Omega Sync
- OneCLI Failover Lambda Plugin PR #224: Integrate DB Clone Plugin
- DB Clone Plugin PR #9: Batch Job Name Definition Updates
- DB Clone Plugin PR #14: Minor bugfixes/enhancements
- DB Clone Plugin PR #22: Update Dependencies
- GemDQ Lite Trigger Lambda PR #25: Add sales comparison lookups for main and consumer files
- 4 Ascent Sales Sync PRs
- DB Clone Plugin PR #17: Lockbox Integration
- DB Clone Plugin PR #18: Ascent-ification of clone plugin l
- DB Clone Plugin PR #20: Make lockbox paths more dynamic
- DB Clone Plugin PR #21: DB Name Map

PR’s Reviewed
- Cure Horizontal Collab Recoveries IAM CAP PR #874: Update GemDQ Lite S3 bucket lifecycle and bogie naming 
- Cure Horizontal Collab Recoveries S3 CAP PR #931: Add S3 event notifications to Sales S3 bucket in QA
- Cure Horizontal Collab Recoveries S3 CAP PR #932: Allow GemDQ Lite Lambda to access Sales S3 bucket
- Cure Horizontal Collab Recoveries IAM CAP PR #890: GemDQ Lite Lambda fix
- GemDQ Lite Trigger Lambda PR #22: QA setup
- GemDQ Lite Glue Comparator PR #16 QA setup

## July
GemDQ Sales discrepancies set up
- S4, S7, S8, S9, S11, S19, S21
- Identified root causes of discrepancies
	- OL Lambda not passing data from DBX to Sales
	- Characteristics Service not processing the repurchased bulk upload job
- GemDQ Lite set up in production

PR’s Created
- Cure Horizontal Collab Recoveries IAM CAP PR #1002: GemDQ Lite Trigger Lambda Prod role creation
- GemDQ Lite Trigger PR #27: Added prod config
- 3 Ascent Sales Sync PR’s
- OneLake Consumer Lambda PR #62: Add Ascent Sales Config and SM migration 
- DPI Persisted Queries PR #963: Added Sales Service Complex Attributes

## August
PR’s Created 
- DPI Persisted Queries PR #1047: Added LOB to Ascent Sales customer info query
- Ascent Sales Service PR #345: Omega Sync
- Ascent Sales Service PR #347: Create whitelist for S3Service
- Omega Sales Service PR #2621: Create Allow List for S3 bucket reads
- Ascent Sales Service PR #320: VulnHunter fix - add S3 buckets allow list
- Ascent Sales Service PR #373: Omega sync

PR’s Reviewed
- Ascent Sales Service PR #344: Add S3 Proxy to Prod Ascent config
- Ascent Sales Service PR #319: VulnHunter Fix - anchor PROCESS_SALE_FILE regex
- Ascent Estates Service PR #312: Omega sync 