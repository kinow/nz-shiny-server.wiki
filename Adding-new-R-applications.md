Adding new R applications consists in a few simple steps:

- Mapping all the dependencies required to install the application. If possible, remove the ones that we have already installed in the server
- Copy an existing task that deploys another application. e.g. https://github.com/kinow/nz-shiny-server/blob/a5a4f9f0e43715ae22c8cd651c117fab5d40d8b4/infra/roles/rapps/tasks/nz_river_app.yml
    * Change the list of dependencies under "# packages needed for the app" to match what you found in the item #1
    * Change the git repository location and git commit under "# check out code"
    * Change the directory matching the name of the git directory you cloned in #2.2 under "# permissions"
- Send a pull request
- A person with access to the server needs to re-run the automation scripts
    * Run the automation scripts against VirtualBox/Vagrant or Docker
    * Run the automation scripts against the virtual machine environments
- Test the application

The work to deploy the first application was tracked on the following links:

* https://github.com/kinow/nz-shiny-server/issues/1
* https://github.com/kinow/nz-shiny-server/commit/04ce9f3fd1a4f316cb5e5a3f1fb9576ef8e23ab3