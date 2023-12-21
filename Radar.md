# Development
| Name | Circle | Date |
|------|--------|------|
| [GraalVM](https://www.thoughtworks.com/radar/platforms/graalvm) | Assess | Nov 2019 |
| [Reactive architectures](https://www.thoughtworks.com/radar/techniques/reactive-architectures) | Trial | Nov 2016 |
| [Quarkus](https://www.thoughtworks.com/radar/languages-and-frameworks/quarkus) | Trial | Oct 2021 |
| [Micronaut](https://www.thoughtworks.com/radar/languages-and-frameworks/micronaut) | Trial | Nov 2019 |
| [ReactiveX](https://www.thoughtworks.com/radar/languages-and-frameworks/reactivex) | Adopt | Mar 2017 |
| [Reactor](https://thoughtworks.com/radar/languages-and-frameworks/reactor) | Trial | Apr 2019 |
| [Vert.x](https://www.thoughtworks.com/radar/platforms/vert-x) | Assess | Oct 2012 |
| [Single threaded servers with asynchronous I/O](https://www.thoughtworks.com/radar/platforms/single-threaded-servers-with-asynchronous-i-o) | Trial | Oct 2012 |
| [Java 17](https://www.thoughtworks.com/radar/languages-and-frameworks/java-17) | Assess | Mar 2022 |
| [OpenTelemetry](https://www.thoughtworks.com/en-us/radar/languages-and-frameworks/opentelemetry) | Trial | Sep 2023 |
| [Micrometer](https://www.thoughtworks.com/en-us/radar/tools/micrometer) | Trial | Mar 2022 |
| [Akka](https://www.thoughtworks.com/en-us/radar/platforms/akka) | Assess | Jan 2014 |

# Security
| Name | Circle | Date | Notes |
|------|--------|------|-------|
| [Zero trust security for CI/CD](https://www.thoughtworks.com/en-us/radar/techniques/zero-trust-security-for-ci-cd) | Trial | Sep 2023 | Minimal possible rights for accounts used in CI/CD and no segreggation of duties, no God account |
| [HashiCorp Vault](https://www.thoughtworks.com/en-us/radar/tools/hashicorp-vault) | Trial | Mar 2017 | Secrets manager |
| [Talisman](https://www.thoughtworks.com/en-us/radar/tools/talisman) | Trial | Mar 2017 | Git prepush hook looking for secrets |
| [Gitrob](https://www.thoughtworks.com/en-us/radar/tools/gitrob) | Assess | Apr 2016 | GitHub repo secrets scanner |
| [Secrets as a service](https://www.thoughtworks.com/en-us/radar/techniques/secrets-as-a-service) | Adopt | Apr 2019 | Secrets management technique |
| [SPIFFE](https://www.thoughtworks.com/en-us/radar/platforms/spiffe) | Assess | Apr 2019 | service identity standard, reference impl SPIRE, used by Istio |
| [Decoupling secret management from source code](https://www.thoughtworks.com/en-us/radar/techniques/decoupling-secret-management-from-source-code) | Trial | Nov 2017 | secret management technique |
| [Blackbox](https://www.thoughtworks.com/en-us/radar/tools/blackbox) | Assess | May 2015 | file encryption in Git, alternatives git-crypt, Trousseau, Mozilla SOPS (1) |
| [Mozilla SOPS](https://www.thoughtworks.com/en-us/radar/tools/mozilla-sops) | Trial | Apr 2023 | file encryption in Git, alternatives git-crypt, Trousseau, BlackBox (1) |

(1) The recommended way is to use secrets manager. However there might be cases it can't be used or those tools might be used to just encrypt configuration without secrets.






