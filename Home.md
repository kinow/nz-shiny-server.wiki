This project contains code that sets up a server for R Shiny, for projects mainly related to New Zealand.

The following sections document an overview of the installation process, in case someone else needs to do the same.

## Servers

We set up a server, with the following resources.

* Ubuntu 16.04 LTS
* 20 GB disk space
* 4 CPU
* 4 GB of memory
* 50 GB attached extra volume for the R scripts & data
* Associated a public IP address

## Initial configuration

The servers were provided by our Cloud solution with a default firewall & security policies (e.g. passwordless SSH logins).

In order to ease installation of the packages with Ansible, we also executed a few commands.

* `apt update && apt upgrade -y`
* `apt-get -y install python`

## Configuration Management


