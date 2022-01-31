### This document will describe the process of updating a clinglxy workflow.
**NOTE: DO NOT MAKE CHANGES DIRECTLY TO WORKFLOWS IN THE CLINGLXY GALAXY INSTANCE **

1. Clone https://github.com/ohsu-comp-bio/galaxy-workflows
1. In the _clinglxydev_ Galaxy instance, make a copy of the published workflow you wish to update, and increment the version number accordingly using the "Rename" option.
1. When testing the workflow, you may need to unpublish the previous version of the workflow you are working on, especially if you are utilizing the automated workflow generation tool.
1. After the workflow has been tested, and you are satisfied with the changes, you can replace the previously published version with this version.
1. From the "Published workflows" menu option, save a copy of this workflow file.
1. Place the file in the appropriate galaxy-workflows repository workflow directory, and add/commit the new file.
1. In the README file, add an entry that gives a quick synopsis of the change that was made for this particular version.
1. Workflow changes will be scheduled and pushed to the production _clinglxy_ instance at a future time.

***Ephemeris***

In order to provide quick and easy reinstallation of tools in case of disaster, we will also maintain a yml file describing toolshed inputs to each workflow.

* Deploy galaxy-workflows repo to your dev server (la-forge).
* Install ephemeris (available on conda).
* Use `workflow-to-tools -w Galaxy-Workflow-<WORKFLOW_NAME>.ga -o Galaxy-Workflow-<WORKFLOW_NAME>.yml -l <WORKFLOW_NAME_NO_VERSION>` to grab all yml tool definitions from workflow ga file.
* Use `shed-tools install -t Galaxy-Workflow-<WORKFLOW_NAME>.yml -g <GALAXY_INSTANCE_URL>` to push toolshed installations automatically.
* Paste only the tool definition entries from the yml file contents in ephemeris/clinglxy_toolshed_tools.yml.  Label section according to conventions in that file.
* Commit those changes to repo.

This should be done for each new workflow, or version upgrade of workflow.
