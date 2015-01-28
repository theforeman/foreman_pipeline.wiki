# Jobs

### Create a Job
Go to main menu, **Integration > Jobs**. Click 'New Job' button on the right.
![](http://i.imgur.com/FZvOQ8K.png)
Fill in the form and submit. 

### Configure a Job
Go to main menu, **Integration > Jobs**. Click on the Job name in the table.

Details tab shows Job overview. Left column shows Job name and how the Job is triggered. Job can be triggered manually, on successfull repository sync and/or content view promotion. Job requires Hostgroup, Compute Resource and Content View to run.

Hostgroup - Specifies the parameters of the host that will be provisioned. All Hostgroup properties, that can be set, should be properly configured (except for Lifecycle Environment). Smart Proxy should contain DHCP feature. Operating should use PXE boot and Katello Kickstart default. For detail see [Foreman doc](http://theforeman.org/manuals/1.6/index.html#1.Foreman1.6Manual).
![](http://i.imgur.com/a7VpQPX.png)

Compute Resource - Compute Resource that will be used by Foreman for provisioning. Only those within configured Compute Profile for selected Hostgroup are displayed in 'Resources' tab. If Job has no Hostgroup set, no Compute resources will show in their tab. When Hostgroup is changed, Compute Resource for the Job is removed and must be set again.


Content View - non-composite Content View containing Repositories with packages that will be installed on the host once provisioning finishes.


### Running a Job

Job run is triggered when Repository included in Job through it's Content View is successfully synced.
  