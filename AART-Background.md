### What is AART?

The [American Immunization Registry Association](https://repository.immregistries.org/) (AIRA) [Measurement & Improvement](https://www.immregistries.org/measurement-improvement) (M&I) project provides independent and regular measurement of Immunization Information System (IIS) functions. The content and structure of these measurements is defined by the [Measurement for Assessment & Certification Advisory Workgroup](https://www.immregistries.org/measurement-for-assessment-certification-advisory-workgroup) (MACAW), reviewed by the AIRA/IIS community, and approved by the AIRA Board of Directors. The [Aggregate Analysis Reporting Tool](https://www.immregistries.org/aggregate-analysis-reporting-tool) (AART) application was created to execute and distribute the results of this measurement. 

# Background and Context

### Measurement and Improvement Initiative: What is it?

![M&I Logo](https://raw.githubusercontent.com/immregistries/aart-dev/master/images/mi.png)

The IIS Measurement and Improvement (M&I) Initiative began in 2015 as an effort to: 
* Test IIS alignment with standards
* Provide IIS with information and assistance to improve

All testing is conducted by AIRA staff, in large part through:
* Connecting with test or pre-production systems
* Submitting test messages
* Analyzing returned messages

### Who is supporting this process?

MACAW – [Measurement for Assessment & Certification Advisory Workgroup](https://www.immregistries.org/measurement-for-assessment-certification-advisory-workgroup)
* Led by IIS/Imm Programs, Vendors

CDC - Centers for Disease Control and Prevention
* Our funders, supporters, and collaborators.

NIST – National Institute of Standards and Technology
* The Information Technology Laboratory is collaborating with AIRA to develop much of the tooling to support measurement.

IIS and Immunization Programs

IIS Vendors

### How many IIS are connected?

![US Map of IIS Connected](https://raw.githubusercontent.com/immregistries/aart-dev/master/images/Connections.png)

* Participation is strong and results are being reviewed and acted upon.
* Partners from ONC and HHS are publicly recognizing improvements in standardization across IIS.
* We are seeing quantitative and documented progress in all areas of quarterly measurement.

### How are IIS doing? 

IIS are showing improvement:

![Transport is Improving](https://raw.githubusercontent.com/immregistries/aart-dev/master/images/Improving1.png)

Many IIS can accept VXU submissions at a basic level:

![Transport is Improving](https://raw.githubusercontent.com/immregistries/aart-dev/master/images/Improving2.png)

Most IIS show support for at least one content area: 

![Transport is Improving](https://raw.githubusercontent.com/immregistries/aart-dev/master/images/Improving3.png)

### How can I get access to my data?

The AART Dashboard gives you access to all reports:

![AART Dashboard View](https://raw.githubusercontent.com/immregistries/aart-dev/master/images/Dashboard.png)

Click to drill down to:

* Measure results and information
* Test case outcomes – expected and actual
* Historical perspectives
* Results from your peers who have shared their data and information

### What support do you have for IIS development teams?

#### Developer Access

Allows developers to do test-driven development, and to test functions and enhancements against M&I measures and tests as they build them.

[Learn more about AART Development Access](AART-Developer-Access)

#### Product Validation

Allows IIS vendors to validate that their base product meets M&I measures and tests.

[Learn more about Product Validation](Product-Validation)


### How are measures developed and approved?

All assessment and validation measures are created, vetted, and approved by the IIS community:

* MACAW Prioritizes, Discusses and Develops Measures
* Measures are Shared with IIS Community For Review and Input
* Comments are Compiled, Measures Updated, MACAW Makes Recommendation to the AIRA Board for Approval

Measures are organized into content areas. New content areas are introduced every year, and older content areas are continued to be measured. 

![Content Areas](https://raw.githubusercontent.com/immregistries/aart-dev/master/images/ContentArea.png)

Each of these content areas are further divided into content areas that are successively implementated:
* Testing and Discovery: Allows for exploration of what can be tested and provides detail that later assessments may not cover. 
* Assessment: Formal measurement of the area as defined by MACAW. 
* Validation: An analysis of the assessment results to create an overall validation determination that will be publicly messaged. 

### How does AIRA conduct testing in AART?

Every quarter the AIRA team is testing different aspects of the IIS functionality. In general this process goes as follows:

![Current Testing Process](https://raw.githubusercontent.com/immregistries/aart-dev/master/images/CurrentTestingProcess.png)

1. AART is connected to IIS UAT/Test/Pre-production system.
2. AIRA staff run test cases (e.g. sending VXU and QBP messages to test HL7)
3. AART generates reports that summarize the results.
4. AIRA staff review the reports to ensure they ran correctly. 
5. AIRA staff release these reports for IIS to review. 
6. The process is repeated, starting at step 2, during the next measurement cycle

### Can IIS vendors join this testing process?

Since the inception of the measurement process some IIS vendors have participated informally. This is now being formalized as part of the IIS Product measurement program. Any IIS vendor or development team can join this program and be tested by the AIRA team. Here are the requirements and restrictions: 

* The IIS product to be tested must be publicly visible so that AART can connect to it and test. 
* IIS vendor must give access credentials to IIS product.
* Reports will be generated during regularly scheduled testing quarters.
* IIS vendor can request report to be run again, but will be completed as time allows. 

### What if I have more questions?

AIRA provides Technical Assistance (TA) to IIS programs and IIS vendors. TA helps accelerate the "Improvement" part of Measurement & Improvement:

* Educating on the functionality of AART
* Clarifying and improving upon standards
* Assisting with developing requirements and planning enhancements

Please contact us at info@immregistries.org to request assistance. 

