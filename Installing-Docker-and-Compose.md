## Docker?

YACS uses docker to (try to) make development and deployment easy and consistent. The current docker-compose setup is designed with a single-host setup in mind. Although a distributed services approach would be desirable for some, we chose to support a single-host setup for now because it is more accessible, requires less devops work, and, most importantly, can easily be deployed to existing resources that are likely already available at most universities at no additional cost. If you disagree with this model, we'd love to hear your proposal for an alternative deployment model.

## Installing docker and docker-compose

See the installation instructions at https://docs.docker.com/compose/install/. This is the point of truth for Docker and compose installation for YACS. Some notes are provided here that may be useful, but defer to the official documentation for any matters of importance.

### Notes for Development:
- In development, feel free to use a virtualized docker install. Packages for docker-compose are available in many linux package managers.
- On macOS, the Docker Toolbox described in the link above is the recommended install process.
- We've had mixed success using Docker Toolbox for Windows. We do not recommend developing or running the server on Windows.

### Notes for Production:
- We strongly recommend you do not use a virtualized install and instead follow the detailed instructions for installing the docker engine on the Linux distribution of your choice (https://docs.docker.com/engine/installation/) (step 1. of the compose official instructions). The installation is a little tedious so please feel free to reach out to us if you have questions.

### General notes on Docker usage
- If installing the docker engine and compose natively on Linux, we recommend following the additional setup to allow non-sudoers to use docker and compose for your system (instructions for this are located in the docker engine installation guide for your system).