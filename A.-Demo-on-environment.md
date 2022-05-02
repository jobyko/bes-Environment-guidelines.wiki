## Demo On Setting up of a O31E lab in a Box a.k.a BeS Lab Box ( Community Edition) ..

* Infra for Dashboard ( Setting up Lighthouse)

* Infra for Red teaming & Blue teaming ( Pen testing/Security testing, Threat Modelling)

* Infra for open source Repo Scan (Github ) / periodic Assessments/Fuzzing/Sigstore etc.

* Infra for Reporting & Patches. (Automated preparation of Reports & publishing Patches )

 

## Demo an environments/playbooks

###  Various type of environments

Based on Bes Tech Stack DO,L&F,A,DA,S ( Similar to CWE w.r.t Be-Secure Platform)

1. DO( include DevOPS & infra tools)

1. L&F ( L&F specific tool chains)

1. A ( Application Specific tool chains )

1. DA ( Multiple environments)

1. S ( Security Tooling)

### Based on OSSProjects ( From AO & OSSPM.js)

### Based on Vulnerability ( From Top 10-25 Annual Vulnerability list ) (Similar to CVE w.r.t to Be-Secure Platform)


### Some Guidelines

* Spin up all the all necessary security tools, security applications required for launching BeS environments and execute BeS playbooks corresponding to the BeS Tech Stack and/or environment .

* BeS Params / configuration needed to access the o31e security tool & applications must be made available to the BeS Environment . This could be done by setting the configuration or passing the configuration params to the bes ansible roles /Environment scripts. These parameter will include tools service endpoints , path to binaries in case of local installation , tool specific configuration files etc.

* O31E lab BeS environment scripts will function independently as the script that provisions security assessment tool chain, aggregates available security services and lists all the environment params needed  for BeS Security Assessment environments & BeS playbooks to execute.

* O31E lab BeS environment scripts will also spin up tools, utilities and services required to consolidate and create summary vulnerability status reports for the respective OSS projects under security test or verification..
 
 