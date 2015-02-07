# User Record Structure

# Debuggers Record Structure
The array _debug_, under each username,  will be associative to booleans in the following areas:

* **user.name**
  * flow_control
  * message_posting
  * message_scan
  * instant_messaging
  * navigation
  * file_io -- **NOTE**: This also currently contains the _per-user_ records, as it's a cluster-effbomb in there
  * misc