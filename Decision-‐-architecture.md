# Background
As I plan for high-frequency trading as well in the future, this needs to be reflected in requirements in various aspects as what architecture or technology stack to use and not all perform in the same manner. Quite opposite there might be quite big differences.
Also the solution needs to deployable to different cloud providers as again, they might have different performance based on location. Even 1 ms can make difference between win or lose.
Additionally the volume of data processed would be pretty big then the architecture and tech stack needs to scale and perform well in terms of memory as well, not just CPU.
The nature of the future system (overall)
* High-frequency processing / trading
* Huge data volume processing
* AI/ML data processing
* Parallelism

# Requirements
* **MUST** Excellent performance
* **MUST** No vendor lock-in

# Options
~~Function-as-a-Service (AWS Lamdba)~~
* (-) Performance affected by [cold starts adding delay](https://docs.aws.amazon.com/lambda/latest/operatorguide/execution-environments.html)
* (-) more expensive for higher loads
* (-) vendor lock-in
* (-) more complicated / unusual deployment
* (-) inefficient development loop
* (-) difficult debugging
* (-) difficult unit testing
* (-) no storage connection pooling
* (-) stateless
* (-) no caching
* (+) prototype quick to market ?

Container
+ all better :)