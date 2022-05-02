* Rename GCP instances with appropriate names ( need to identify proper naming conventions for the servers but can go with the below ones for now) 
1. O31E_Application server (hosts all applications including GitLab CE, CI-CD tools, Commercial Security tools as well as Open Source tools(they will need to be hosted on virtual box instances in this server))
2. O31E_Repository server (hosts all identified repositories to be utilized in the server)
3. O31E_Sandbox server (provides infrastructure to create environments and perform various security assessments)
4. O31E_Web server (hosts O31E Website, Dashboard)

* For the O31E_Repository server
1. Include GEM repository, NuGet repository, have it connected with the artifactory tool
2. Include vagrant boxes in this server
* Rename Experimentation Server as O31E_Sandbox server
* Include OpenApp in the O31E_Application server
* Include CI-CD tools like Jenkins in the O31E_Application server
* Each application hosted on the O31E_Application server should be made available as a service to Wiproites ( Need to think through how to achieve this – Sumod)
* Wiproites should have access to GitLab (need to figure out how to achieve this – Joby & Sumod. Lets first install GitLab CE on O31E_Application Server and then explore this.)
* Need to have discussion with Vinod on Blockchain tools and test networks for Blockchain solutions.
* Future scenarios (need to define the approach later on, our first focus will be to set up the lab) –
Failover
Patching
OS upgrade