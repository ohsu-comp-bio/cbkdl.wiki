# Contents
- [Versioning Custom/Local Tools](#version_tools)
    - [By Git Releases](#git_release)
    - [Local Toolshed](#tool_shed)
- [Conda Envs for Private Git Repos](#conda_private_repos)

# Versioning Custom/Local Tools <a name="version_tools"></a>

## By Git Release <a name="git_release"></a>

We expect the code base or tool to be tagged and released in order to appropriately organize the tool in galaxy.

1. Tag the code:
```
#Create a Tag
git tag -a v0.1.0 -m "my version 0.1.0"

#Tag a specific commit
git tag -a v0.1.0 9fceb02

#Push your tag
git push origin v0.1.0
```
2. [Create a release](https://help.github.com/en/articles/creating-releases#automatically-creating-releases) that points to the tag just created. 

3. Contact your friendly Galaxy admin and request to install your tool for the release just created. Wait, you are the admin? Oh, keep following along then.

4. Create a new directory under `galaxy/tools` named after the git repo.
```
cd galaxy/tools
mkdir my_galaxy_tool
```
5. Download the archived release. 
```
cd my_galaxy_tool
wget https://github.com/organization/my_galaxy_tool/archive/v0.1.0.tar.gz
tar -zxvf v0.1.0.tar.gz
```
6. Add the tool to the `galaxy/tool_conf.xml`
```
<section id="best_tool" name="Best Tool Ever">
    <tool file="my_galaxy_tool/v0.1.0/tool.xml"/>
</section>
```
# Local Toolshed <a name="tool_shed"></a>
This section describes the process for preparing tools for a toolshed (usually local). This documentation does not thoroughly describe preparing tools for the public Galaxy Toolshed, but instead the "bare minimum" needed for our local toolshed.

Set up planemo config in `~/.planemo.yml`:
```
shed_username: "creason"
sheds:
  galaxy2shed:
    key: "rAndOMaPIkEy123"
    url: "https://galaxy.ohsu.edu/toolshed/"
```
Create `.shed.yml` file:
```
owner: "creason"
remote_repository_url: "https://github.com/ohsu-comp-bio/compbio-galaxy-wrappers/tree/master/bam-matcher"
homepage_url: "https://bitbucket.org/sacgf/bam-matcher/wiki/Home"
categories:
  - "CompBio Galaxy Wrappers"
repositories:
  bam-matcher:
    description: "Compare two BAM files to see if they are from the same samples"
    include:
      - bam-matcher.conf
      - bam-matcher.xml
      - tool_data_table_conf.xml.sample
      - tool-data/all_fasta.loc.sample
```
Lint tool. 
For this 'bare-minimum' local toolshed it's okay if "Failed linting". Warnings are okay too, like ".. WARNING: No tests found, most tools should define test cases." Just make sure there were no ERRORS. 
This is probably not the case for Galaxy Toolshed. 
```
planemo shed_lint --tools
```
Create and Upload tool to shed:
```
planemo shed_create --shed_target galaxy2shed
```
Update an existing toolshed by pushing to repo running this
```
planemo shed_update --shed_target galaxy2shed
```
More docs for [.shed.yaml file](https://planemo.readthedocs.io/en/latest/standards/docs/best_practices/shed_yml.html).

# Conda Envs for Private Git Repos <a name="conda_private_repos"></a>

For real world examples on exacloud, please refer to the [Exacloud Galaxy documentation](https://github.com/ohsu-comp-bio/exacloud_galaxy/wiki/Managing-Custom-Tools#conda_private_repos).