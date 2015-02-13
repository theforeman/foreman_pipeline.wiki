## Jobs

### Create a Job
Go to main menu, **Integration > Jobs**. Click 'New Job' button on the right.
![](http://i.imgur.com/UswdJFj.png)
Fill in the form and submit. 

### Configure a Job
Go to main menu, **Integration > Jobs**. Click on the Job name in the table.
![](http://i.imgur.com/UnML3V1.png)

**Details** - Show Job overview. Left column shows Job name and how the Job is triggered. Job can be triggered manually, on successfull Repository sync and/or Content View promotion. Job requires Hostgroup, Compute Resource, Content View, Jenkins Instance and Lifecycle Environmnet to run.
![](http://i.imgur.com/5yKfL6y.png)

**Hostgroup** - Specifies the parameters of the host that will be provisioned. All Hostgroup properties, that can be set, should be properly configured (except for Lifecycle Environment). Smart Proxy should contain DHCP feature. Operating should use PXE boot and Katello Kickstart default. For detail see [Foreman doc](http://theforeman.org/manuals/1.6/index.html#1.Foreman1.6Manual).
![](http://i.imgur.com/CB8oegf.png)

**Compute Resource** - Compute Resource that will be used by Foreman for provisioning. Only those within configured Compute Profile for selected Hostgroup are displayed in 'Resources' tab. If Job has no Hostgroup set, no Compute resources will show in their tab. When Hostgroup is changed, Compute Resource for the Job is removed and must be set again.
![](http://i.imgur.com/J9yTam0.png)

**Content View** - non-composite Content View containing Repositories with yum packages that will be installed on the host once provisioning finishes.
![](http://i.imgur.com/Zk8dLeg.png)

**Tests** - test files to be handed over to Jenkins Instance for execution.
![](http://i.imgur.com/u5YBNaO.png)

**Jenkins Instance** - represents a Jenkins server that will carry out the build.
![](http://i.imgur.com/lJmxUqY.png)

**To Environment** - here is selected target Lifecycle Environment for the Job.
![](http://i.imgur.com/cfAtGSj.png)

### Run a Job

There are 3 possible ways to run a Job.

1.  Job is triggered when Repository included in Job through it's Content View is successfully synced.
1.  Job is triggered when Content View included in Job gets successfully promoted/published.
1.  Job is triggered manually.

These options are set when job is created and may be changed in Job's details tab.


## Tests

Tests represent test files that will be handed over to Jenkins for execution.

### Create Test
Go to main menu, **Integration > Tests**. Click on the 'New Test' button on the right.

### Configure Test
Go to main menu, **Integration > Tests**. Click on the Test name in the table.

**Upload file content** - Allows uploading of test content from an existing file. Click on the 'Choose file' button, then on the 'Upload' button. Plus sign next to 'Content' shows the current content of the uploaded test. 

NOTE: in progress

## Jenkins Instances
Abstract representation of real Jenkins servers at our disposal.

### Create Jenkins Instance
Go to main menu, **Integration > Jenkins Instances**. Click on the 'New Jenkins Instance' button on the right.

### Configure Jenkins Instance

```
dig +short jenkins.example.com
nslookup jenkins.example.com

ssh-keyscan [hostname],[ip_address] >> ~/.ssh/known_hosts

ssh-keygen -f ~/.ssh/foreman-jenkins -t rsa -N '' -q

cat ~/.ssh/foreman-jenkins.pub | ssh root@jenkins.example.com "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

root@jenkins.example.com's password:

ssh -i ~/.ssh/foreman-jenkins root@jenkins.example.com

Last login: Fri Feb 13 10:31:39 2015 from <somewhere>
```
Got to main menu, **Integration > Jenkins Instances**. Click on the Jenkins Instance Name in the table.

**Test Jenkins reachability** - Click on the 'Jenkins reachable?' button. If Jenkins can be reached, success message with Jenkins server version will be displayed.
 
NOTE: in progress
  