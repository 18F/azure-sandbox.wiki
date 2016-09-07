Jenkins2 supports pipelines with a DSL

Still no good support for configuration, a consistent API, or a consistent CLI

See discussion here: https://groups.google.com/forum/#!topic/jenkinsci-dev/vbXK7JJekFw%5B76-100%5D from the Jenkins2.0 proposal discussion on Jenkins Developer Google group. 

> I think that with the config-management/devops trend, it would be a good thing that Jenkins can really be configured from scratch through (most simple possible) CLI/API calls. It's currently possible but requires a quite high-level knowledge of Jenkins internals to achieve (groovy scripts, and so on).

> For the jobs part, IMO things like the Job DSL Plugin to handle job versioning and durable management are great. And that would be great to have an equivalent for the instance.  Something like a high-level language (say DSL) to describe the server configuration.config itself.

Job DSL plugin: https://wiki.jenkins-ci.org/display/JENKINS/Job+DSL+Plugin https://github.com/jenkinsci/job-dsl-plugin/

Consensus that Jenkins needed an API/CLI that was authoritative for management of the system, but no evidence that work has been undertaken.

Interesting talk no the struggles a Puppeteer had in automating Jenkins: https://speakerdeck.com/jhoblitt/puppet-vs-jenkins-a-tale-of-types-and-providers. 

> Not an XML config lang, rather: serialized java objects in files.

In Chef, the Jenkins cookbook continues to be well-supported. Interesting caveats about `jenkins_job` and XML munging; and the non-idempotency of `jenkins_script` for Groovy.

ToDo:
- [ ] Understand support Job DSL w/in an automation framework.

