# Requirements
* Excellent networking performance
* Good CPU and memory performance
* Exchanges connection libraries available (e.g. ccxt)
* Big community
* Easy to learn
* Mature ecosystem
* Big community
* Great multithreading model
* Good cloud provider support (where applicable)
* Good IDE support

Inherited from overall architecture and tech stack(?)
* No vendor lock-in

# Options
**Java**
* (+) Excellent networking performance
* (+) good enough CPU and memory performance
  * (+) good performance on GraalVM but not compatible with all libs (?)
* (+) Exchanges connection libraries available
  * ~~open source [XChange](https://github.com/knowm/XChange)~~
    * Cannot change URL to test instance, URL hard-coded
  * potentially easy bridging to CCXT - JS or Python on GraalVM
* (+) Easy to learn
  * Already known world, only new domains
* (+) Mature ecosystem
* (+) Big community
  * though Java not much used in crypto space (actually in this microservice only XChange vs CCXT is the issue)
* (+) Great multithreading model
  * Significantly improved in JDK 21
* (+) Good cloud provider support (where applicable)
  * Universally supported across the space
* (+) Good IDE support
  * I can stay with eclipse

~~Go~~
* (+) great CPU and memory performance
* (-) small community
* (-) no exchanges connection libraries available
  * I would end up to maintain a lot of stuff myself

~~Rust~~
* (+) excellent CPU and memory performance
* (-) small community
* (-) no exchanges connection libraries available
  * I would end up to maintain a lot of stuff myself

~~Node.js (JavaScript / TypeScript)~~
* (-) bad performance

~~Python~~
* (-) bad performance
***
