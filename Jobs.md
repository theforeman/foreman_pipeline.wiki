### Create a Job
Go to main menu, **Pipeline > Jobs**. Click 'New Job' button on the right.
![](http://i.imgur.com/UswdJFj.png)
Fill in the form and submit. 

### Configure a Job
Go to main menu, **Pipeline > Jobs**. Click on the Job name in the table.
![](http://i.imgur.com/UnML3V1.png)

**Details** - Show Job overview. Left column shows Job name and how the Job is triggered. Job can be triggered manually, on successfull Repository sync and/or Content View promotion. Job requires Hostgroup, Compute Resource, Content View, Jenkins Instance and Lifecycle Environmnet to run.
![](http://i.imgur.com/5yKfL6y.png)

**Hostgroup** - Specifies the parameters of the host that will be provisioned. All Hostgroup properties, that can be set, should be properly configured (except for Lifecycle Environment). Smart Proxy should contain DHCP feature. Operating systems used during development were Fedora 19 with PXE boot and Katello Kickstart default,  CentOS 6 with PXE boot and Katello Kickstart for RHEL - you may need to modify templates and enable repos containing puppet, subscription-manager and katello-agent for CentOS. New foreman_pipeline_jenkins_pubkey snippet is available in provisioning templates, you **have to modify** your provisioning template **manually** and make it use this snippet. For detail on hostgroups and provisioning see [Foreman doc](http://theforeman.org/manuals/1.6/index.html#1.Foreman1.6Manual).
![](http://i.imgur.com/CB8oegf.png)

**Compute Resource** - Compute Resource that will be used by Foreman for provisioning. Only those within configured Compute Profile for selected Hostgroup are displayed in 'Resources' tab. If Job has no Hostgroup set, no Compute resources will show in their tab. When Hostgroup is changed, Compute Resource for the Job is removed and must be set again.
![](http://i.imgur.com/J9yTam0.png)

**Content View** - non-composite Content View containing Repositories with yum packages that will be installed on the host once provisioning finishes.
![](http://i.imgur.com/Zk8dLeg.png)

**Jenkins Instances** - Jenkins Instances are configured here. Choose the desired Jenkins Instance from the list and click 'Set Jenkins Instance'.


**Environment** - Lifecycle environment Paths and target Lifecycle Environment for the Job are selected here.
![](http://i.imgur.com/xvaUm8T.png)
In the Add tab, select the Environment paths and assign them to the Job.
![](http://i.imgur.com/e0YEOg3.png)
After that, proceed with Environment selection.
![](http://i.imgur.com/zRFjWRs.png)
Only Environments in selected paths will be displayed and may be assigned. 
![](http://i.imgur.com/F1M05qD.png)

**Jenkins Projects** - existing projects in Jenkins that are assigned to this job. All assigned projects are built when job runs. Projects are described in detail [here](https:///github.com/xprazak2/foreman-pipeline/wiki/Jenkins-Projects).

### Run a Job

There are 3 possible ways to run a Job.

1.  Job is triggered when Repository included in Job through it's Content View is successfully synced.
1.  Job is triggered when Content View included in Job gets successfully promoted/published.
1.  Job is triggered manually.

These options are set when job is created and may be changed in Job's details tab.

### Promote a Content view

When Job finishes and all Jenkins projects assigned to him are built with success on Jenkins server, Content View assigned to the Job may be promoted to the next Environment. Whether or not the Content View gets promoted depends on the number of 'To Environments' the Job is configured with. For more details on Environments, see xxx. 