Our goal is to integrate AART into your team's software development cycle. 

* [Understand the history of AART and M&I](AART-Background)
* [Learn about AART-Dev](AART-Dev)
* [Ready to sign up?](AART-Dev-Access-Request)


## System Architecture

![AART System Architecture](https://raw.githubusercontent.com/immregistries/aart-dev/master/images/IIS%20Software%20Dev%20Setup.png)

The IIS community has access to a common testing system where all official Production and IIS testing is conducted by the AIRA Measurement & Improvement team. Individual instances of AART are also available for IIS software development teams to use for ad-hoc testing in preparation for more formal testing later. These systems are copied from the primary system on the following schedule:
* New versions of the AART software are released monthly and all public AART systems are upgraded around the first of every month. The AART software versions is indicated on the bottom-right hand corner of every page and include the month the software is intended for use. For example: `AART Version 2.21.4 Apr 2020` This version is intended to be available for use during the month of April 2020. The next version released would be 'AART Version 2.22.* May 2020' and would be expected to be deployed around May 1, 2020. This version will also be deployed automatically to all IIS software team instances as well. 
* The database (which includes all settings, user accounts, configurations, test definitions, report configurations, and testing data) is copied from production into all IIS Dev Team instances once every quarter (around January 1, April 1, July 1, October 1) of the year. This ensures that these setups have the same resources and configurations as the primary system. But it also means that after a quarter of testing all information in the IIS Dev Team instances will be deleted and refreshed with the latest version from the primary system. Only tests executed by AIRA M&I staff on the primary AART system will be retained after one measurement quarter. 

## Authentication

Login credentials for IIS Developer Team instances are copied quarterly from the primary AART system. The credentials are copied in with the quarterly database refresh cycle. This has several consequences:
* Users can use the same credentials from the primary AART system and they will work with the vendor specific application (if they are considered as part of that IIS Dev Team.)
* Updating passwords or creating new accounts in the primary system will NOT automatically update these in the IIS Development Team systems. 
* Only users who are considered a part of the IIS Development team will be moved to the IIS Development Team system. 

Please contact AIRA if you need to update credentials or user information in the IIS Development Team system. These changes must be made first in the primary system and then a database refresh cycle initiated to bring these changes into the development system. 