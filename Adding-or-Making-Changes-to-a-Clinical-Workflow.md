### This document will describe the process of updating a clinglxy workflow.
**NOTE: DO NOT MAKE CHANGES DIRECTLY TO WORKFLOWS IN THE CLINGLXY GALAXY INSTANCE **

1. Clone https://github.com/ohsu-comp-bio/galaxy-workflows
1. In the _clinglxydev_ Galaxy instance, make a copy of the published workflow you wish to update, and increment the version number accordingly using the "Rename" option.
1. When testing the workflow, you may need to unpublish the previous version of the workflow you are working on, especially if you are utilizing the automated workflow generation tool.
    * For automated workflow generation, add the input files for the workflow as a new folder in Galaxy: Shared Data | Data Libraries | AUTO_RESOURCES
         * For large zipped reference VCFs, add to `/home/groups/clinical/clinglxydev/installed/galaxy_resources/vcf` and link directly from the server instead of copying into the galaxy file system: In the newly created workflow resource folder, Datasets | from Path (check "Link files instead of copying", enter full path of the vcf and select the appropriate file type under Type eg vcf_bgzip), and click Import
         * Note: for some reference vcfs, we may need to split multiple alternate alleles and vt normalize
    * In CGD dev, make sure that the new panel is included under Sequencing Panel (Illumina Tech | Sequencing Panel) and Ordered Test (Illumina Tech | Ordered Test)
1. After the workflow has been tested, and you are satisfied with the changes, you can replace the previously published version with this version.
1. From the "Published workflows" menu option, save a copy of this workflow file.
1. Place the file in the appropriate galaxy-workflows repository workflow directory, and add/commit the new file.
1. In the README file, add an entry that gives a quick synopsis of the change that was made for this particular version.
1. Workflow changes will be scheduled and pushed to the production _clinglxy_ instance at a future time.

***clinglxy***
1. Import the .ga file via the workflows interface.
1. Remove the "imported from" portion of the workflow name.
1. Check to make sure all of the tools have been properly imported by going to the edit workflow interface.  If they have not, a Galaxy zergling handoff may be needed (eg. supervisorctl start the zergling that is not running).
1. Publish the workflow.
1. Don't forget to create a data library with your input files.
1. Test, of course!

***Ephemeris***

In order to provide quick and easy reinstallation of tools in case of disaster, we will also maintain a yml file describing toolshed inputs to each workflow.

* Deploy galaxy-workflows repo to your dev server (la-forge).
* Install ephemeris (available on conda).
* Use `workflow-to-tools -w Galaxy-Workflow-<WORKFLOW_NAME>.ga -o Galaxy-Workflow-<WORKFLOW_NAME>.yml -l <WORKFLOW_NAME_NO_VERSION>` to grab all yml tool definitions from workflow ga file.
* Paste only the tool definition entries from the yml file contents in ephemeris/clinglxy_toolshed_tools.yml.  Label section according to conventions in that file.
* Commit those changes to repo.
* Use `shed-tools install -t clinglxy_toolshed_tools.yml -g <GALAXY_INSTANCE_URL>` to push toolshed installations automatically.

This should be done for each new workflow, or version upgrade of workflow.
