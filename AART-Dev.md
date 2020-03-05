Initially, AART was configured to connect directly to IIS pre-production systems and provide measurement of software that was either soon to be or already in production, and some access was allowed for IIS vendors who were interested. However most IIS vendors continued to release software to IIS that would then fail in pre-production measurement. Therefore, in 2019 MACAW proposed adding support for IIS vendors to have direct access to AART to allow for self-measurement so that IIS vendors could release software that was prepared for IIS measurement. 

In 2020, AIRA began the process of rolling out support for Developer access:
* IIS vendors may request from AIRA a dedicated AART testing environment.
* AIRA will create an IIS specific testing environment and give admin credentials to the IIS development team.
* The IIS development team may execute any measurements currently supported by AART, as often as needed to support development and testing. 

### Project Phases

The roll out of the developer functionality will proceed in two phases. The first phase scope has been determined and is being rolled out. Requests for the second phase are still being collected and the scope and timing is not yet determined. 

#### Phase 1: Support for developers

Will allow software developers, software teams, quality engineers to run ad-hoc reports at any time needed. These same tests may be re-executed as often as needed. Each software team will be given a dedicated AART environment. 

#### Phase 2: (Proposed) Support for Continuous Integration & Continuous Delivery (CI/CD) 

There is a proposal for future functionality to allow software teams to include AART testing as part of an automated build and testing cycle. This would require AART to expose an API that could be used by an automated build system to schedule and then inspect the results of testing. If your software team would be interested in this type of functionality, please contact the AART team to give details on what type of functionality would be most useful to your project. 

This phase would also likely require a local installation of AART and NIST tools, as this is expected to be an intense use of computing resources. AIRA and NIST are looking at the potential of using Docker. 

### AART-Dev Refresh Cycle

AART software is updated and refreshed every month, at the beginning of the month. As part of this refresh cycle, each AART-Dev instance will be scrubbed and reset for testing. This will ensure that the software and setup stay in-sync with AART production and reflect the latest improvements for testing. 

As part of this refresh all previously run reports will be deleted and the system reset to the starting point for access. This means that previously run reports cannot be saved from month-to-month. 

A long term history of how your system works can be kept if you participate as well in the AART Product Validation program. The ideal AART testing process would be:
* Use the AART-Dev instance to conduct regular tests to ensure software is working properly before release.
* Participate in AART Product Validation and provide a stable release version of software that can be regularly tested by the AART team. 

### AART-Dev Deployment Location

The initial plan is to deploy the AART-Dev server on AIRA test servers. This means that the IIS product to be tested must be exposed and visible outside the development team's network. This may be problematic for some teams, so we have a few technical solutions that might help in this area.

We are also researching the use of Docker instances to allow local deployment of AART and the NIST test tools. However this is not complete and will likely be part of a Phase 2 rollout. 


