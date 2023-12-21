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
| [Long-lived branches with Gitflow](https://www.thoughtworks.com/en-us/radar/techniques/long-lived-branches-with-gitflow) | Hold | May 2020 | |


# IDE Tooling
| Name | Circle | Date | Notes |
|------|--------|------|-------|
| [Open-source LLMs for coding](https://www.thoughtworks.com/en-us/radar/tools/open-source-llms-for-coding) | Assess | Sep 2023 | |
| [Codeium](https://www.thoughtworks.com/en-us/radar/tools/codeium) | Assess | Sep 2023 | AI coding assistant, free for one (?) |
| [Tabnine](https://www.thoughtworks.com/en-us/radar/tools/tabnine) | Assess | Sep 2023 | AI coding assistant, free for one (?) |
| [GitHub Copilot](https://www.thoughtworks.com/en-us/radar/tools/github-copilot) | Trial | Sep 2023 | AI coding assistant |
| [Visual Studio Code](https://www.thoughtworks.com/en-us/radar/tools/visual-studio-code) | Trial | Nov 2018 | |

# Security
| Name | Circle | Date | Notes |
|------|--------|------|-------|
| [Zero trust security for CI/CD](https://www.thoughtworks.com/en-us/radar/techniques/zero-trust-security-for-ci-cd) | Trial | Sep 2023 | Minimal possible rights for accounts used in CI/CD and no segreggation of duties, no God account |
| [HashiCorp Vault](https://www.thoughtworks.com/en-us/radar/tools/hashicorp-vault) | Trial | Mar 2017 | Secrets manager - vault |
| [Talisman](https://www.thoughtworks.com/en-us/radar/tools/talisman) | Trial | Mar 2017 | Git prepush hook looking for secrets |
| [GitHub push protection](https://www.thoughtworks.com/en-us/radar/techniques/github-push-protection) | Assess | Oct 2022 | GitHub's solution to prevent pushing secrets |
| [Gitrob](https://www.thoughtworks.com/en-us/radar/tools/gitrob) | Assess | Apr 2016 | GitHub repo secrets scanner |
| [Gitleaks](https://www.thoughtworks.com/en-us/radar/tools/gitleaks) | Trial | Apr 2023 | Git pre-commit hook looking for secrets or in pipeline, alternative to the two above? |
| [git-secrets](https://www.thoughtworks.com/en-us/radar/tools/git-secrets) | Trial | Nov 2018 | Git repo secrets scanner, pre-commit hook |
| [Yelp detect-secrets](https://www.thoughtworks.com/en-us/radar/tools/yelp-detect-secrets) | Assess | Apr 2021 | Git repo secrets scanner, pre-commit hook |
| [Secrets as a service](https://www.thoughtworks.com/en-us/radar/techniques/secrets-as-a-service) | Adopt | Apr 2019 | Secrets management technique |
| [SPIFFE](https://www.thoughtworks.com/en-us/radar/platforms/spiffe) | Assess | Apr 2019 | service identity standard, reference impl SPIRE, used by Istio |
| [Decoupling secret management from source code](https://www.thoughtworks.com/en-us/radar/techniques/decoupling-secret-management-from-source-code) | Trial | Nov 2017 | secret management technique |
| [Blackbox](https://www.thoughtworks.com/en-us/radar/tools/blackbox) | Assess | May 2015 | file encryption in Git, alternatives git-crypt, Trousseau, Mozilla SOPS (1) |
| [Mozilla SOPS](https://www.thoughtworks.com/en-us/radar/tools/mozilla-sops) | Trial | Apr 2023 | file encryption in Git, alternatives git-crypt, Trousseau, BlackBox (1) |
| [Teller](https://www.thoughtworks.com/en-us/radar/tools/teller) | Assess | Oct 2022 | secret manager connecting to 3rd party vaults like Vault or cloud solutions |
| [LGTM](https://www.thoughtworks.com/en-us/radar/tools/lgtm) | Assess | Oct 2020 | SAST, integrated to GitHub as its Security Scanning using CodeQL |
| [TruffleHog](https://www.thoughtworks.com/en-us/radar/tools/trufflehog) | Trial | Apr 2023 | SAST |
| [Dependency health checks to counter package hallucinations](https://www.thoughtworks.com/en-us/radar/techniques/dependency-health-checks-to-counter-package-hallucinations) | Assess | Sep 2023 | |

(1) The recommended way is to use secrets manager. However there might be cases it can't be used or those tools might be used to just encrypt configuration without secrets.

# CI\CD
| Name | Circle | Date | Notes |
|------|--------|------|-------|
| [Distributed version control](https://www.thoughtworks.com/en-us/radar/tools/distributed-version-control) | Trial | Apr 2010 | |
| [Git](https://www.thoughtworks.com/en-us/radar/tools/git) | Adopt | Mar 2012 | VCS |
| [GitHub](https://www.thoughtworks.com/en-us/radar/tools/github) | Adopt | Mar 2012 | not only repo |
| [GitHub Actions](https://www.thoughtworks.com/en-us/radar/platforms/github-actions) | Adopt | Apr 2023 | CI\CD |
| [OIDC for GitHub Actions](https://www.thoughtworks.com/en-us/radar/techniques/oidc-for-github-actions) | Trial | Sep 2023 | a way to implement zero trust security for CI\CD for Actions |
| [Reusable workflows in Github Actions](https://www.thoughtworks.com/en-us/radar/platforms/reusable-workflows-in-github-actions) | Trial | Mar 2022 | CI\CD composition |
| ~~[GitHub merge queue](https://www.thoughtworks.com/en-us/radar/tools/github-merge-queue)~~ | Assess | Sep 2023 | emulate trunk-based dev on long-lived feature branches approach, not useful when I am alone |
| ~~[GitHub Codespaces](https://www.thoughtworks.com/en-us/radar/tools/github-codespaces)~~ | Assess | Mar 2022 | dev environment in GitHub cloud, not useful when I am alone |
| [CI\CD infrastructure as a service](https://www.thoughtworks.com/en-us/radar/techniques/ci-cd-infrastructure-as-a-service) | Adopt | Apr 2023 | |
| [Dependabot](https://www.thoughtworks.com/en-us/radar/tools/dependabot) | Adopt | Oct 2020 | automatic dependency upgrades |
| [Cosign](https://www.thoughtworks.com/en-us/radar/tools/cosign) | Assess | Oct 2021 | signing OCI, important part of Software supply chain security, part of sigstore |
| [Development environments in the cloud](https://www.thoughtworks.com/en-us/radar/techniques/development-environments-in-the-cloud) | Trial | Jul 2014 | |

# Ops
| Name | Circle | Date | Notes |
|------|--------|------|-------|
| [GitOps](https://www.thoughtworks.com/en-us/radar/techniques/gitops) | Assess | Sep 2023 | IaC, CaC in Git principles |
| [Ansible](https://www.thoughtworks.com/en-us/radar/tools/ansible) | **Adopt** | Jul 2014 | IaC - server configuration, alt Chef, Puppet |
| [Puppet](https://www.thoughtworks.com/en-us/radar/tools/puppet) | Trial | Aug 2010 | IaC - server configuration, probably choosing Ansible |
| [Terraform](https://www.thoughtworks.com/en-us/radar/tools/terraform) | **Adopt** | Apr 2019 | IaC (server instantiation by Ansible) - environment provisioning |
| [Infrastructure as code](https://www.thoughtworks.com/en-us/radar/techniques/infrastructure-as-code) | **Adopt** | May 2020 | |
| [Pipelines for infrastructure as code](https://www.thoughtworks.com/en-us/radar/techniques/pipelines-for-infrastructure-as-code) | **Adopt** | Nov 2019 | |
| [Testinfra](https://www.thoughtworks.com/en-us/radar/tools/testinfra) | Assess | Mar 2017 | server configuration testing |
| [Serverspec](https://www.thoughtworks.com/en-us/radar/tools/serverspec) | Trial | Nov 2016 | server configuration testing |
| [Kubernetes](https://www.thoughtworks.com/en-us/radar/platforms/kubernetes) | **Adopt** | May 2018 | container orchestration |
| [Kubernetes Operators](https://www.thoughtworks.com/en-us/radar/tools/kubernetes-operators) | Assess | Apr 2019 | |
| [Crossplane](https://www.thoughtworks.com/en-us/radar/tools/crossplane) | Assess | Oct 2021 | 

# Other
| Name | Circle | Date | Notes |
|------|--------|------|-------|
| [Git based CMS/Git for non-code](https://www.thoughtworks.com/en-us/radar/techniques/git-based-cms-git-for-non-code) | Assess | May 2015 | non-code content, e.g. CMS, articles, blogs in Git |








