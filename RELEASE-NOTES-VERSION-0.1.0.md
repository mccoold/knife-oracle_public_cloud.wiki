**Orchestrations**
* orchestrations are fully tested 
You can create, delete, start and stop.   The Chef client is installed on start and deleted on stop.

**Knife.rb**
* You can now keep OPC parameters in the knife.rb file
  * knife[:opc_id_domain] = '<value>'
  * knife[:opc_username] = '<value>'
  * knife[:opc_rest_endpoint] = '<value>'
  * knife[:opc_ssh_identity_file] = "<value>"

Better Error checking though out the code