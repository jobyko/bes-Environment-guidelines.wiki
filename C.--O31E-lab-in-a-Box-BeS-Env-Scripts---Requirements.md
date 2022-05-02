* Spin up all the all necessary security tools, security applications required for launching BeS environments and execute BeS playbooks corresponding to the BeS Tech Stack and/or environment .

* BeS Params / configuration needed to access the o31e security tool & applications must be made available to the BeS Environment . This could be done by setting the configuration or passing the configuration params to the bes ansible roles /Environment scripts. These parameter will include tools service endpoints , path to binaries in case of local installation , tool specific configuration files etc.

* O31E lab BeS environment scripts will function independently as the script that provisions security assessment tool chain, aggregates available security services and lists all the environment params needed  for BeS Security Assessment environments & BeS playbooks to execute.

* O31E lab BeS environment scripts will also spin up tools, utilities and services required to consolidate and create summary vulnerability status reports for the respective OSS projects under security test or verification..
