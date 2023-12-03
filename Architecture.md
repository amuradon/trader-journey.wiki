**Requirements**
  * **MUST** Rapid development / delivery
  * **MUST** Cost effective
  * **MUST** Simple to use and learn
  * **MUST** Great documentation
  * **MUST** Easy and light-fast to spawn an environment
  * **MUST** Isolation of testing environments
  * **SHOULD** Big enough community
  * **SHOULD** Built-in HA, resiliency and scaling
  * **SHOULD** Free tier

Serverless
* Pros
  * Little infra maintenance
  * Rapid setup
  * Billing per usage
  * Cheaper for little used apps
  * Multiple languages
  * Built-in high availability
  * Built-in resiliency
  * Built-in automatic scaling
  * Oriented on fast development / deliveries
* Cons
  * Complicated local development ?
  * More expensive for big loads
  * Not all libs designed to run in lambda

For now I am choosing AWS as the cloud provider for those reasons
  * Most used and mature
  * I have some knowledge from my job (Barclays) and can cross-utilize on both sides

https://aws.amazon.com/getting-started/decision-guides/containers-on-aws-how-to-choose/

It boils down to these 4 options
* Lambda (serverless function)
  * Very granular
  * Runs / charged only when executing
  * Free tier
* App Runner (serverless container)
  * Container running all the time
  * Free tier
* Lightsail (x)
  * No Free tier, only trial
* Elastic Beanstalk
  * Free tier