# O31E Lab in a box demo

## Infra for Dashboard ( Setting up Lighthouse)

### Dashboard Infra composition:

1. Substrate 

Single VM (OAH-BES-VM)

2. Ansible Roles: 

ansible role for Hygieia

ansible role for chrome

3. Environments: 

bes_O31E_lab_dashboard_ce

4. Playbook 

### TO DO List

* Confirmation and creation of substrate
* Identification of s/w to be bundled into the Dashboard environment
* Creation of ansible roles for the s/w to be installed in the Dashboard environment
* Identification of playbooks
* Creation of playbooks

## Infra for setting up Red teaming & Blue teaming

### Red teaming & Blue teaming infra composition

1. Substrate 

Multiple VM (OAH-BES-VM)

2. Ansible Roles: 

ansible role for SonarQube

ansible role for chrome

3. Environments: 

bes_O31E_lab_secTest_ce

4. Playbook 

### TO DO List

* Confirmation and creation of substrate
* Identification of s/w to be bundled into the Dashboard environment
* Creation of ansible roles for the s/w to be installed in the Red teaming environment and Blue teaming environment
* Identification of playbooks
* Creation of playbooks


## Substrate 

oah-bes-vm (single vm)

## Additional environments

### Environment for setting up dashboard

This environment used to set up dashboard to preview the vulnerability assessment report as well as the patches available. 

**Environment name**

bes_O31E_lab_dashboard_ce

**Tool composition**

Hygieia

### Environment for Red teaming & Blue teaming activities 

This environment used for installing tools necessary for red teaming and blue teaming activities.
   
**Environment name**

bes_O31E_lab_secTest_ce

**Tool composition**

SonarQube

### Environment for Repo scan and fuzzing

Environment designed to install tools for performing repository scan and fuzzing.

**Environment name**

bes_O31E_lab_assessment_ce

**Tool composition**

OSS-Fuzz


### Environment for preparing vulnerability assessment report and generating patches

Environment for automated preparation of Reports and publishing Patches to the dashboard

**Environment name**

bes_O31E_lab_report_ce

**Tool composition**

TBD

## Additional roles

### Role for installing Hygieia

**Role name**

ansible-role-bes-hygieia 

**Description**

The role used to install hygieia using the environment, _bes_O31E_lab_dashboard_ce_

### Role for installing SonarQube

**Role name**

ansible-role-bes-sonarqube

**Description**

The role used to install SonarQube using the environment, _bes_O31E_lab_secTest_ce_

### Role for installing OSS-Fuzz

**Role name**

ansible-role-bes-oss-fuzz

**Description**

The role used to install OSS-Fuzz using the environment, _bes_O31E_lab_assessment_ce_



## Additional playbooks

### Playbook for publishing report

Playbook contains instruction  to generate a vulnerability report from the output of fuzzing

**Playbook name**

besman-generate-oss-fuzz-report-playbook

**Interaction**

Manual



