## January
- Calculated latency and throughput for services affected by TMP (Account, Cure Payment, Transaction)

PR's Created
- TMP PR #1: init cdk creation & file structure
- TMP PR #3: init file structure
- TMP PR #5: Add Python linter
- TMP PR #6: 7ps Integration

PR's Reviewed
- TMP PR #2: init Bogiefile creation
- TMP PR #4: Update ci_server from n1 to n2
- TMP PR #9: Moved requirements.txt to pipenv for OPL compliance
- TMP PR #10: Placeholder lambdas to pass Jenkins build

## February
- I was the voice that spoke up on somewhat unrealistic deadlines related to TMP prototype demo
	- encouraged others to speak up
- Interceptor Lambda CDK Setup
- led the process of onboarding media delivery service to Ra
- Identified workflow POC for Acct2pk, Acct3pk
	- Omega acct ID to retrieve customer information from RA
- Helped Don with DPI Onboarding
	- Showing him how to send multiple queries simultaneously
	- Usage of `c1-graphql-client-java` and `shared-encrypt` libraries to make GraphQL queries and obtain Acct2pk
- Helped Abhi from Team Renova with DPI Onboarding - Transaction Service
	- Explaining how to map customer attributes from Omega to DPI Supergraph
	- Explaining workflow of using accountId to get list of customers from Omega and filtering on customer role
	- Making queries to Account Service QA using Exchange and Postman
	- Recommending the usage of shared-encrypt library to obtain Acct2pk rather than making API call to do so
	- Explaining how to get encryption secret/salt values from Chamber of Secrets
	- Utilizing `c1-graphql-client-java` library 

PR's Created
- TMP PR #27: Config Store (DynamoDB) CDK setup
- TMP PR #38: Logging Construct CDK Setup

PR's Reviewed
- TMP PR #13: Add OAuth to Updater lambda

## March
PR's Created
- Media Delivery Service PR #1285: GraphQL DPI Onboarding

PR's Reviewed
- TMP PR #101: Include Canadian/Transaction endpoint
- TMP PR #102: Setup CloudWaze
- TMP PR #103: Vault Auth Role for Interceptor & Updater in QA
- Letter Service PR #855: GraphQL DPI Onboarding

## April
- Completed DPI Prod intake for Media Delivery
- Helped Dwij from Team IPA with DPI Onboarding
	- Explaining workflow of using Account Service to get list of customers, then filtering by customer role
	- Helping test querying DPI (QA) from local setup - providing test accounts, explaining sorId, using proper encryption secret/salt values
	- Explaining sourceCustomerId and its relation to Omega customerId

PR's Created
- Media Delivery Service PR #1299: Acceptance Test Modernization
	- Upgrading Cucumber and JUnit libraries

PR's Reviewed
- TMP PR #131: Add OpenTelemetry with context propagation
- TMP PR #135: Small Enhancements to Logging
- TMP PR #136: No Mirror Requests Component Tests
- TMP PR #137: Updated performance tests and added latest test results

## May
- Helped Chandra with DPI Onboarding - Sales Service
	- Explaining workflow from having Omega accountId to retrieving customer information from RA (acct2pk, acct3pk)
	- Utilizing `shared-encrypt` and `c1-graphql-client-java` libraries
	- 7PS configuration (IAM roles, Fargate config, secrets)
	- Update S3 bucket policies
- TMM4 Presentation at in person PI planning

PR's Created
- MDS PR #1342: Resolved production release issues for Media Delivery related to failing acceptance tests

## June
- Bankruptcy Service LLD

PR’s Created
- MDS PR #1357: 7PS Onboarding

## July
- Splunk dashboard for MDS Phase 1 validation
- Presented 2 Lambdas for setting CloudWatch Log retention policies 

PR’s Created
- BK PR #1133: Customer Core DPI + Optimizely Integration

## September
- Identified 730k transactions in DLQ consistently re running every half hour. Clearing this saved $500/mo in Cloudwatch costs

PR’s Created
- BK PR #1160: Customer Core DPI Onboarding for Address, Customer Role, and Card Number

PR’s Reviewed
- Sales Service PR #2111: Phase 2 DPI Customer Attributes - Sales Service

## October
- Handled On Call events related to TMP and BK Secured Card
- Customer Core/Modern Core Streams Validation Design Doc and presented to senior engineers
- Updated Media Delivery Service Splunk dashboard

PR's Created
- Media Delivery Service PR #1495: Eliminate GOAWAY errors and NullPointerExceptions in DPI process

PR's Reviewed 
- Maintenance Service PR #1812: DPI Customer Information Onboarding

## November 
- Raised a number of issues around a common library proposed to be used by many teams, catching problems before they occur. DPI Adapter Library

PR’s Reviewed
- Sales Service PR #2164: Change scope of customer role and remove cache from optimizely
- Letter Service PR #991: Phase 2 DPI Attributes
- CR Shared GQL Adapter PR #93: Refactor and Annotation
- CR Shared GQL Adapter PR #95: DPI GraphQL name fixes (customer voice contact status reason and individual customer taxpayer id)
- Bankruptcy Service PR #1224: Added MC Charge Off Stream
- Maintenance Service PR #1818: DPI Adapter Library Integration

PR’s Created
- MDS PR #1506: Updates to Address Residence Type DPI Mapping
- CR Shared GQL Adapter PR #104: Add mapping for Residence Type

## December
Worked to resolve Adapter bugs
- support of multiple method signatures
- Support for observable return types
Recognizing that the use of persisted queries may require an upgrade to the Java GraphQL client library - and it did

PR’s Created
- CR Shared GQL Adapter PR #125: Add support for Observable return types 
- DPI Persisted Queries PR #273: Added Media Delivery Service persisted queries
- Bankruptcy Service PR #1244: Onboard to DPI Persisted Queries
- Media Delivery Service PR #1538: Onboard to DPI Persisted Queries
- DPI Persisted Queries PR #294: Added Maintenance Service Persisted Queries

PR’s Reviewed
- Maintenance Service PR #1817: MC Streams Integration
- DPI Persisted Queries PR #267: Added BK Service persisted queries 
- DPI Persisted Queries PR #268: Added Sales Service persisted queries
