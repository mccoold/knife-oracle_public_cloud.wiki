**Orchestrations**
* orchestrations are fully tested 
You can create, delete, start and stop.   The Chef client is installed on start and deleted on stop.

**Knife.rb**
* You can now keep OPC parameters in the knife.rb file
  * knife[:opc_id_domain] = '<value>'
  * knife[:opc_username] = '<value>'
  * knife[:opc_rest_endpoint] = '<value>'
  * knife[:opc_ssh_identity_file] = "<value>"


**Node Attributes:**
The plug-in now populates Node attributes:
  * Cloud
      * Provider
      * Public IP
      * Private IP
      * Cloud Service


Better Error checking though out the code

* Notes
Tested for this build: 
* orchestration   _stop, start, create, delete, list, details_
* jcs _create, list, delete_
* dbcs _create, list, delete_
* soa has an issue with the REST API on the Oracle side

