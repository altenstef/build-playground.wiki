# Directory structure
For advanced users who want to change something or if you just want to know where to find stuff, i'll try to give you an overview of the setup that is used for this playground:

Directory Structure: (leaving out not-important files)
```
* build-playground      | Root folder containing the archive in this repository
  * bblayers.conf       | pre-configured yocto layer configuration file. is copied into the docker container.
  * local.conf          | pre-configured yocto configuration (RPI4 based). is copied into the docker container
  * local.conf.rpi      | pre-configured yocto configuration for RPI4, for backup purposes.
  * local.conf.qemu     | pre-configured yocto configuration for QEMU emulator for backup purposes. 
  * initialize.sh       | init / startup script for docker container to do the checkout of the required layers for the first time. skipped if already done.
  * build-folder        | folder where the layers are checked out and building is done. 'mounted' into the docker container on /opt/build-directory
    * yocto             | root working dir, checkout of poky (yocto base)
      * meta-rasperrypi | checkout of the meta-raspberry pi layer for the settings / configuration. 
      * meta-alten-playground | special layer for this playground, containing image definitions and simple application 
      * oe-init-build-env | script for sourcing your shell to setup the build environment for building with yocto.
      * build           | the yocto 'workdir':
         * conf         | containing configuration files (bblayers.conf and local.conf); using local.conf you can change the machine for instance
         * tmp          | the actual working directory containing intermediate results (work) and final results (deploy)
         * sstate-cache | shared state cache, contains (hashed) intermediate results, yocto does smart reusability
         * downloads    | here the downloads for all recipe sources are placed. 
```       