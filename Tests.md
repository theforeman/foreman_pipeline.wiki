Tests represent test files that will be handed over to Jenkins for execution.

### Create Test
Go to main menu, **Integration > Tests**. Click on the 'New Test' button on the right.

### Configure Test
Go to main menu, **Integration > Tests**. Click on the Test name in the table.

![](http://i.imgur.com/l46oabj.png)

**Upload file content** - Allows uploading of test content from an existing file. Click on the 'Choose file' button, then on the 'Upload' button. Plus sign next to 'Content' shows the current content of the uploaded test. 

![](http://i.imgur.com/ZDIolp6.png)

**Specify build step** - Since test is an arbitrary file, it is necessary to instruct Jenkins what to do with it. Shell script can be started quite easily, we can use erb to fill in the filename for us:
```
sh ./<%= filename %>
```
If you have a Ruby test file, you may need to write something like this to get it going:
```
#!/bin/bash -l
rvm use 1.9.3@global
ruby <%= filename %>
```
