The is 1 of 2 applications created by a 3rd party.  This app is a node.js application running on linux specifically used to integrate Salesforce login within IBHS' Wordpress web site.

IBHS Web Site <----->  OpenShift[Node.js] <-------> SalesForce

The deployment of this app is straightforward:
- Modify this git repo
- Log onto OpenShift (IBHS' Account)
- Rerun the build

The build will initiate a pull from this repo and a new node.js container will be created with this code.