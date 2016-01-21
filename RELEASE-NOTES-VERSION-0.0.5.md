**Overview**
* This release is primarily meant to be a hardening/bugfix release.  Several of the REST interfaces on the Oracle Public cloud had changed recently resulting in a lot of the functions not working.  
* This version of the plugin has been tested on chefdk 0.10.0 and chef client 12.3.  
* The majority of this release is testing this gem and its dependency gems for full functionality.

**Enhancements**
* There is also more compute and soa functionality in this version.  
    * There is a bug in the REST responses on the Oracle cloud for SOA so the plugin will get errors for create, the instance does get create but the progress can not be tracked and chef does not get bootstrapped.  
        * Oracle is aware of the issue.

I will be reviewing and updating the documentation soon