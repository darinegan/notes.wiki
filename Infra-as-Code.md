> "Faster is Safer" [2016 State of DevOps Report]

## Definition
Applying tools & practices from software engineering to infrastructure.

## Principles
  - All your stuff can be rebuilt
  - All your things are disposable (e.g. "Cattle vs. Pets")
  - Everything is consistent
  - Your designs will change

## Practices
  - Infrastructure Definitions
    - Define infrastructure in files
    - Benefits: Repeatable, Visible, Versionable, Testable
  - Pipelines to manage changes
    - Validate changes to definitions & promote across envs
  - Continuous Change Mgmt
    - Small, frequent changes, fast feedback
    - Quality & Compliance validated for every change
    - Effort focused on the delivery process
  - Configuration Synchronisation
    - Config agents continuously re-apply current definitions
    - Enforces automated config mgmt process
    - Ensures automation is always working, relevant & correct
    - Identifies issues immediately
  - Server Templates (Managing change)
    - Provisioning Trade-Off
      - Elements provisioned when building the template vs. creating instances
    - Alternate strategy
      - Immutable servers (Rebuild servers)
      - Container services (Build & Deploy new containers)

## Examples
- Single application / environment
- Server images as a service
- Shared Infra Stack

## Sources
1. [2016 State of DevOps Report](https://puppet.com/resources/whitepaper/2016-state-of-devops-report)
1. [Implementing infrastructure as code - Kief Morris (ThoughtWorks) - Velocity 2016 - New York, New York: Video Compilation](https://www.safaribooksonline.com/library/view/velocity-2016-/9781491944653/video261551.html)