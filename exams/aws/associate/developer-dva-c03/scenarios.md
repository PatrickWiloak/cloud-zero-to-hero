---
last-updated: 2026-12-05
exam-version: DVA-C03
difficulty: intermediate
---

# DVA-C03 Scenarios by Exam Task

Worked design and debugging situations, one or more per task; for a quiz, use the [practice questions](../../../../resources/practice-questions/aws-developer-associate-dva-c03.md), and for the exam overview see the [guide README](README.md).

Each block gives a situation, the pattern that fits it and the tempting wrong answers with the reason each is wrong. The task headings follow the official exam guide (read 2026-12-05):

**[📖 DVA-C03 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03.html)** - Domains, weights and task statements

## Domain 1: Development with AWS Services (30%)

## Task 1.1: Develop code for applications hosted on AWS

### Reject malformed requests before they reach the backend
**Scenario**: A REST API in API Gateway fronts a Lambda function that creates customer records. Clients often send bodies with missing fields, and every bad request still invokes the function, which then fails. The team wants bad requests turned away at the API.

**Solution Pattern**:
- Define a model (a JSON schema) for the request body and attach a request validator to the method.
- API Gateway checks the body against the schema, and checks that required parameters are present, before it calls the integration.
- A request that fails validation gets a 400 response straight from API Gateway, and the validation result goes to CloudWatch Logs. The function is not called.

**Common Distractors**:
- Marking a query string parameter as required to enforce its format (wrong - parameter validation only checks that the parameter is present and not blank, not its type or format)
- Validating only inside the Lambda function (wrong - it works, but every bad request still costs an invocation, which is what the team wants to stop)
- Adding a model without a validator on the method (wrong - validation runs only when a request validator is assigned to the method)

**[📖 Request validation for REST APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-method-request-validation.html)** - What basic validation checks and the 400 response

## Task 1.2: Develop code for AWS Lambda

### Reach a private database from a Lambda function
**Scenario**: A Lambda function must query an RDS database that sits in private subnets with no public endpoint. The function also calls a public third-party API.

**Solution Pattern**:
- Attach the function to the VPC through the private subnets that hold the database, with a security group the database allows.
- Give the execution role the network interface permissions, for example the `AWSLambdaVPCAccessExecutionRole` managed policy.
- Once attached, the function can only reach what the VPC can reach. For the third-party API, route the private subnets' internet traffic through a NAT gateway in a public subnet.

**Common Distractors**:
- Attaching the function to a public subnet so it can reach the internet (wrong - a public subnet gives the function neither internet access nor a public IP address)
- Making the database publicly accessible so the function can stay outside the VPC (wrong - it exposes the database instead of connecting the function privately)
- Expecting internet access to carry on after attaching the function to the VPC (wrong - an attached function can only reach resources available within that VPC unless the VPC has internet access)

**[📖 Giving Lambda functions access to resources in an Amazon VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html)** - Required permissions, private subnets and internet access
**[📖 Enable internet access for VPC-connected Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html)** - Private subnets routed through a NAT gateway

### One bad record stalls a stream consumer
**Scenario**: A Lambda function reads a Kinesis data stream. One malformed record makes the function throw an error, and processing on that shard stops while the other shards carry on. The team wants the shard to keep moving and the failed batch kept for investigation.

**Solution Pattern**:
- On the event source mapping, turn on `BisectBatchOnFunctionError` so a failed batch is split in two to isolate the bad record. Splitting does not use up the retry quota.
- Set `MaximumRetryAttempts` and `MaximumRecordAgeInSeconds` to values that fit the use case, so Lambda gives up on a batch instead of retrying until the records expire.
- Add an on-failure destination (SQS, SNS, S3 or Kafka). SQS and SNS receive only metadata (shard id and sequence numbers), so read the records back from the stream before they expire; an S3 destination also receives the whole invocation record.

**Common Distractors**:
- Relying on the default settings (wrong - with defaults Lambda retries until the records expire, so one bad record can block the shard for up to a week)
- Configuring a Lambda destination for asynchronous invocation (wrong - stream sources use an event source mapping, and its on-failure destination is set on the mapping)
- Expecting an SQS on-failure destination to hold the failed records (wrong - it holds metadata only; the payload is included only for S3 destinations)

**[📖 Retain discarded batch records for a Kinesis Data Streams event source in Lambda](https://docs.aws.amazon.com/lambda/latest/dg/kinesis-on-failure-destination.html)** - Retry settings, bisecting and on-failure destinations

## Task 1.3: Use data stores during application development

### Expire session items automatically
**Scenario**: An app stores user sessions in DynamoDB. Sessions should disappear 24 hours after the last activity, the team does not want to run a cleanup job, and expired sessions must never be treated as valid.

**Solution Pattern**:
- Turn on Time to Live (TTL) for the table and name an attribute, for example `expiresAt`.
- On each write, store the expiry as a Number in Unix epoch time in seconds.
- DynamoDB deletes expired items without using write throughput, but typically within a few days of expiry, not at the exact second. So the app also filters out items whose `expiresAt` is in the past, using a filter expression on Query and Scan.

**Common Distractors**:
- Storing the expiry as an ISO date string (wrong - items whose TTL attribute is not a Number are ignored by the TTL process)
- Assuming an item vanishes the moment it expires (wrong - deletion usually happens within a few days, so expired items can still come back from reads)
- A scheduled Lambda function that scans and deletes old items (wrong - it works, but it costs read and write capacity that TTL deletes do not)

**[📖 Using time to live (TTL) in DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)** - Attribute format, deletion timing and filtering expired items

## Domain 2: Security (26%)

## Task 2.1: Implement authentication and authorization

### Write to another account's bucket from code
**Scenario**: A reporting service in account A must put files into an S3 bucket owned by account B. Account B's team does not want any IAM users or long-term access keys created for this.

**Solution Pattern**:
- In account B (the trusting account), create a role that names account A as a trusted entity and has a permissions policy limited to the one bucket.
- In account A, allow the service's own role `sts:AssumeRole` on that role's ARN.
- The service calls `AssumeRole` through the SDK and uses the temporary credentials it gets back, which carry only the role's permissions and have an expiry time.

**Common Distractors**:
- Creating an IAM user in account B and storing its access keys in account A (wrong - long-term keys are exactly what account B ruled out)
- Granting `sts:AssumeRole` in account A only (wrong - the role in account B must also trust account A, or the call is denied)
- Expecting the service to keep its account A permissions while it uses the role (wrong - only one set of permissions is in effect at a time)

**[📖 IAM tutorial: Delegate access across AWS accounts using IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)** - Trust in the destination account, AssumeRole in the originating account

## Task 2.2: Implement encryption and manage sensitive data

### Get database credentials into Lambda safely and cheaply
**Scenario**: A Lambda function reads its database password from a plain environment variable. Security wants the password in Secrets Manager with rotation, and the team worries that calling Secrets Manager on every invocation will add latency and cost.

**Solution Pattern**:
- Store the credentials in Secrets Manager and grant the execution role `secretsmanager:GetSecretValue` on that secret only.
- Add the AWS Parameters and Secrets Lambda Extension as a layer. The function asks a local HTTP endpoint (port 2773 by default) for the secret, and the extension caches it (300 seconds by default).
- If the secret rotates often, lower `SECRETS_MANAGER_TTL` or request the `AWSCURRENT` staging label so the function does not hold a stale value.
- If the function is attached to a VPC, add a Secrets Manager VPC endpoint so the extension can reach the service.

**Common Distractors**:
- Calling `GetSecretValue` through the SDK on every invocation (wrong - it works, but the caching approaches exist to avoid an API call per invocation)
- Keeping the password in an environment variable and rotating it by redeploying (wrong - rotation should not need a code or configuration change)
- Keeping the default 300-second cache with a secret that rotates every few minutes (wrong - the function can keep using an outdated value until the cache expires)

**[📖 Use Secrets Manager secrets in Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/with-secrets-manager.html)** - Extension, cache settings and rotation
**[📖 Use AWS Secrets Manager secrets in AWS Lambda functions](https://docs.aws.amazon.com/secretsmanager/latest/userguide/retrieving-secrets_lambda.html)** - The VPC endpoint requirement

## Task 2.3: Mitigate security risks of AI services

### Keep customer PII out of a support assistant and its logs
**Scenario**: A support assistant built on Amazon Bedrock summarises customer chats. Agents must not see card numbers or email addresses in the summaries, and model invocation logging is turned on for debugging, so the logs must not expose that data either.

**Solution Pattern**:
- Apply an Amazon Bedrock guardrail with sensitive information filters. Choose PII types such as `CREDIT_DEBIT_CARD_NUMBER` and `EMAIL` and set them to mask, so detected values are replaced with the type name (for example `{EMAIL}`). Add a regex filter for in-house ids such as booking references.
- Set input and output actions separately if prompts and responses need different treatment.
- Put a CloudWatch Logs data protection policy on the invocation log group. Sensitive data is masked when it is ingested, and only principals with `logs:Unmask` can see the original.

**Common Distractors**:
- Relying on the guardrail to clean the invocation logs (wrong - masking applies only to prompts and responses; the `input` field in the invocation logs keeps the original request)
- Setting the PII types to block (wrong for this case - block rejects the whole prompt or response, while the agents still need the summary)
- Adding the data protection policy later and expecting older log events to be masked (wrong - only events ingested after the policy is set are masked)
- Counting on the guardrail to mask PII the model writes into tool call arguments (wrong - the filter evaluates text content only, not tool inputs, tool results or tool definitions)

**[📖 Remove PII from conversations by using sensitive information filters](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-sensitive-filters.html)** - Block and mask modes, PII types and what masking does not cover
**[📖 Help protect sensitive log data with masking](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/mask-sensitive-log-data.html)** - Log group data protection policies and `logs:Unmask`

## Domain 3: Testing and Deployment (22%)

## Task 3.1: Prepare application artifacts

### Change a setting without a redeploy, and undo it automatically
**Scenario**: A team wants to turn on a new checkout feature for a growing share of users over an hour, without deploying new code, and to switch it back off automatically if the error rate alarm fires.

**Solution Pattern**:
- Keep the flag in AWS AppConfig instead of in the code package or an environment variable.
- Deploy it with a deployment strategy: a linear or exponential type, a step percentage (growth factor) and a deployment time.
- Set a bake time and attach the CloudWatch alarm. If the alarm fires, AppConfig rolls the deployment back. AppConfig needs permissions to roll back on alarms.

**Common Distractors**:
- A Lambda environment variable for the flag (wrong - changing it is a configuration update to the function, with no gradual rollout or alarm-based rollback)
- Treating the deployment time as a timeout (wrong - it is the window over which the rollout is spread)
- Setting a bake time without granting AppConfig permission to use CloudWatch alarms (wrong - automatic rollback needs those permissions)

**[📖 Working with deployment strategies](https://docs.aws.amazon.com/appconfig/latest/userguide/appconfig-creating-deployment-strategy.html)** - Deployment type, growth factor, deployment time and bake time

## Task 3.2: Implement and automate application testing

### Unblock the front-end team before the backend exists
**Scenario**: The web team needs a working `GET /orders/{id}` endpoint to build and test against this sprint. The backend team will not finish the real integration for weeks, and the web team wants to test both the success path and an error path.

**Solution Pattern**:
- Create the method in API Gateway with a mock integration. API Gateway generates the response itself, with no backend.
- In the integration request mapping template, return a status code such as `{"statusCode": 200}`, and map a matching integration response with a sample body.
- Use logic in the request template (for example on a query parameter) to return a 500 for the error path, so both paths can be tested.
- Swap in the real integration later without changing the URL the web team calls.

**Common Distractors**:
- A Lambda function that returns hard-coded JSON (weaker - it is code to write and deploy when API Gateway can return the response itself)
- Large response templates in a mock (wrong - mocks are not meant for large templates; AWS suggests a Lambda integration for that)
- Waiting for the backend before writing front-end tests (wrong - mock integrations exist to unblock dependent teams)

**[📖 Mock integrations for REST APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-mock-integration.html)** - How mock responses and status codes are configured

## Task 3.3: Deploy code by using CI/CD services

### Stop a bad container image from replacing a healthy service
**Scenario**: An ECS service on Fargate uses rolling updates. A new image crashes on startup, and the deployment keeps launching tasks that fail. The team wants a failed deployment to roll back on its own.

**Solution Pattern**:
- Turn on the deployment circuit breaker with rollback for the service (`deploymentCircuitBreaker={enable=true,rollback=true}`).
- The circuit breaker counts tasks that never reach RUNNING, then tasks that fail load balancer, Cloud Map or container health checks. At the failure threshold it marks the deployment FAILED and rolls back to the last COMPLETED deployment.
- Create an EventBridge rule on `SERVICE_DEPLOYMENT_FAILED` so people hear about it.

**Common Distractors**:
- Turning on the circuit breaker for a service that uses the blue/green (CodeDeploy) controller (wrong - the circuit breaker supports only the rolling update `ECS` deployment controller)
- Turning on the circuit breaker without rollback (wrong - the deployment is marked FAILED and launches no new tasks, but it does not return to the last good version)
- Expecting a rollback when no earlier deployment is COMPLETED (wrong - with no COMPLETED deployment to return to, the deployment stalls)

**[📖 How the Amazon ECS deployment circuit breaker detects failures](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html)** - Failure stages, thresholds and rollback

### A human sign-off between staging and production
**Scenario**: A CodePipeline pipeline deploys to staging and then production. The release manager wants to try the staging site before anything reaches production, and wants an email when a release is waiting.

**Solution Pattern**:
- Add a manual approval action at the start of the production stage. The pipeline stops at that action.
- Point the action at an SNS topic in the same Region as the pipeline, with the release manager's email subscribed. Add the staging URL as the URL for review.
- Grant approve and reject permissions only to the roles that should make the call.

**Common Distractors**:
- Expecting an unanswered approval to wait forever (wrong - if no one responds within seven days the action is marked Failed and the pipeline does not continue)
- An SNS topic in a different Region from the pipeline (wrong - the topic must be in the same Region)
- Treating a rejection as a pause (wrong - a rejection fails the stage and that execution does not resume)

**[📖 Add a manual approval action to a stage](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals.html)** - Stop, notify, approve or reject, and the seven-day limit

## Domain 4: Troubleshooting and Optimization (22%)

## Task 4.1: Assist in a root cause analysis

### A stack update failed and rolled back
**Scenario**: A SAM deploy of a stack fails and the stack rolls back. The developer sees a long list of events and does not know which one matters. In a second stack, an EC2 instance never sends its success signal, and the instance is deleted before anyone can log in.

**Solution Pattern**:
- In the stack events, filter by the operation ID and use the failure filter to find the failure event, then read its status reason. That message, from CloudFormation or the service involved, usually names the cause.
- Check the usual causes: missing IAM permissions on the underlying service, invalid property values, or a quota being hit (a replacement creates the new resource before deleting the old one).
- For an instance that never signals, read `/var/log/cfn-init.log` and `/var/log/cloud-init.log`. Either disable rollback on failure so the instance survives, or publish the logs to CloudWatch.

**Common Distractors**:
- Deleting and recreating the stack to clear the error (wrong - the cause is still in the template, permissions or quotas; read the failure event's status reason first)
- Fixing the resource by hand in the console (wrong - changes made outside CloudFormation can leave the stack unable to update or roll back)
- Assuming CloudFormation permissions alone are enough (wrong - you also need permission to use the services the template creates)

**[📖 Troubleshooting CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html)** - Stack events, status reasons and common errors

## Task 4.2: Apply logging, monitoring, and observability best practices

### A business metric from Lambda without extra API calls
**Scenario**: A checkout function should publish an `OrderValue` metric per payment method, so the team can alarm on a drop. They also want to look at the full log event behind any odd data point, and they do not want to call `PutMetricData` from the function.

**Solution Pattern**:
- Write structured JSON log lines in CloudWatch embedded metric format (by hand or with a client library). CloudWatch extracts the metric from the log asynchronously.
- The function needs `logs:PutLogEvents` (already part of normal Lambda logging) but not `cloudwatch:PutMetricData`.
- Alarm on the extracted metric, and use Logs Insights on the same log events to investigate.

**Common Distractors**:
- Using `requestId` as a metric dimension (wrong - every unique dimension combination becomes a separate custom metric, which drives up cost)
- A `PutMetricData` call in the handler (wrong here - it needs the `cloudwatch:PutMetricData` permission and an API call per invocation, which is what the team wanted to avoid)
- Assuming each extracted data point arrives exactly once (wrong - embedded metric format guarantees at-least-once delivery, so a duplicate value can occasionally occur)

**[📖 Embedding metrics within logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html)** - Embedded metric format, permissions and dimension cost

## Task 4.3: Optimize applications by using AWS services and features

### A CPU-bound function is slow at the default memory
**Scenario**: An image-thumbnail function runs at 128 MB and takes several seconds per image. CloudWatch shows memory use far below the limit, so the team assumes memory is not the problem.

**Solution Pattern**:
- Raise the memory setting. Lambda allocates CPU in proportion to memory, so a CPU-bound function speeds up even if it never uses the extra memory. At 1,769 MB a function has the equivalent of one vCPU.
- Measure duration at several sizes with the open source AWS Lambda Power Tuning tool, or opt in to AWS Compute Optimizer memory recommendations (x86_64 functions only).
- Memory can be set from 128 MB to 10,240 MB in 1 MB steps.

**Common Distractors**:
- Leaving memory alone because usage is low (wrong - memory is also the CPU control, so low memory use does not mean the function has enough compute)
- Provisioned concurrency (wrong - it pre-initializes execution environments to cut cold start latency, not slow work inside each invocation)
- Raising the timeout (wrong - it lets the slow function finish without making it faster)

**[📖 Configure Lambda function memory](https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html)** - Memory range, CPU scaling and tuning tools
**[📖 Configuring provisioned concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)** - What pre-initialized environments do and do not fix
