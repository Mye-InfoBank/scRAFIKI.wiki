This document will guide you through the process of running an instance of cellxgene on a HPC or local machine. The main dependency is Docker & docker-compose and a h5ad file, that stores the scRNA-seq data along with annotations.

# Adapting Docker files
The setup to start cellxgene using Docker includes 2 files, a Dockerfile and docker-compose.yml. The first is used to install cellxgene and its dependencies, the second is used to build to separate instance for the two atlas files we are using at the moment. In theory, this can be extended to many more instances, depending on how many atlas h5ad files we have.
It is important to have both files located **in the same directory** when you start the setup later.
## Dockerfile
This file should be left as it is. It simply installs cellxgene and its dependencies in a Docker container.
## docker-compose.yml
As mentioned above, this file currently creates two Docker containers, which both start an independent instance of cellxgene using one provided h5ad atlas file each. These are the services you can see in the file called ‘ibd’ and ‘brca’.
The structure of the file should be left as is, only some minor changes have to be made to account for your local system settings:

The first step you have to take is storing these files somewhere on your system from which you will start the whole Docker setup later. In our case, these locations are `/localssd/cost/atlas/[ibd:brca]` (see lines 12 and 21). In this directory, you should also create a folder called `annotations` which will store all user-generated annotations in cellxgene.
In our case, both atlas files are called `merged.h5ad` (see lines 13 and 22). This has to be changed, depending on how you name these files in your system.
The final step is to find two ports that are free on your system. Currently we are using ports 5456 and 5457. In the ideal scenario, these ports are free on your system and nothing has to be changed. If this is not the case (you will see an error message once you try to start the Docker setup relating to a port that is already in use), you have to change them in line 9 and 13 (or 18 and 22).

```yml
version: '3.5'


services:
  ibd:
    image: bigdatainbiomedicine/sc-cellxgene:1.0
    expose: 
      - 5456
    network_mode: host
    volumes:
      - /localssd/cost/atlas/ibd:/atlas
    command: ["launch", "/atlas/merged.h5ad", "-p 5456", "--title=ibd-atlas", "-v", "--user-generated-data-dir=/atlas/annotations"]
  brca:
    image: bigdatainbiomedicine/sc-cellxgene:1.0
    expose: 
      - 5457
    network_mode: host
    volumes:
      - /localssd/cost/atlas/brca:/atlas
    command: ["launch", "/atlas/merged.h5ad", "-p 5457", "--title=breast-cancer-atlas", "-v", "--user-generated-data-dir=/atlas/annotations"]
```

# Starting the setup
Now you can simply call `docker-compose up –build -d` from within the directory in which both the Dockerfile and docker-compose.yml are located. It will build the cellxgene image first and then create the container that is specified in the docker-compose.yml.
If you navigate to `localhost:5456` in your browser, you can now find the running instance of cellxgene (the port here has to be adapted depending on step 3 above). Right now, you can only access it from the local machine or within your VPN in case you run with a HPC.
If you want to export this instance publicly, you will most likely talk to your local IT support about how this is handled in your lab.
