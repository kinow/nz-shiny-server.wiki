Adding new R applications to the Shiny server can be done following the step below:

- 1 Map all the dependencies required to install the application. If possible, remove the ones that we have already [installed in the server](https://github.com/kinow/nz-shiny-server/blob/master/infra/vars/default.yml#L35)
- 2 Copy an existing task that deploys another application. e.g. https://github.com/kinow/nz-shiny-server/blob/a5a4f9f0e43715ae22c8cd651c117fab5d40d8b4/infra/roles/rapps/tasks/nz_river_app.yml
    * 2.1 Change the list of dependencies under "# packages needed for the app" to match what you found in the step 1
    * 2.2 Change the git repository location and git commit under "# check out code"
    * 2.3 Change the directory matching the name of the git directory you cloned in step 2.2 under "# permissions"
- 3 Send a pull request
- 4 A person with access to the server needs to re-run the automation scripts
    * 4.1 Run the automation scripts against VirtualBox/Vagrant or Docker
    * 4.2 Run the automation scripts against the virtual machine environments
- 5 Test the application

In case you run into any problem, report an issue with the step number, the error message, and as much information as possible at https://github.com/kinow/nz-shiny-server/issues/new

The work to deploy the first application was tracked on the issue and commit below:

* https://github.com/kinow/nz-shiny-server/issues/1
* https://github.com/kinow/nz-shiny-server/commit/04ce9f3fd1a4f316cb5e5a3f1fb9576ef8e23ab3