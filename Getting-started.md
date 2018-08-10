<a name="PageTop"></a>

This tutorial page provides the basics on how to set up Docker on one's local computer and then connect to an eddy4R Docker container in order to use NEON eddy4R R package (see section 2.1 Install Docker and 2.2 Access eddy4R). Alternative methods to use eddy4R without Docker are also provided in section 2.3. eddy4R team currently only provide support to use eddy4R in Dockerized Rstudio, not for the alternative methods.  

The directions for how to access eddy4R comes from:

Metzger, S., D. Durden, C. Sturtevant, H. Luo, N. Pingintha-durden, and T. Sachs (2017). eddy4R 0.2.0: a DevOps model for community-extensible processing and analysis of eddy-covariance data based on R, Git, Docker, and HDF5. Geoscientific Model Development 10:3189–3206. doi: 
<a href="https://www.geosci-model-dev.net/10/3189/2017/" target="_blank">10.5194/gmd-10-3189-2017</a>. 

</div>

Content on this page includes:

- [2.1 Install Docker](#InstallDocker)
- [2.2 Access eddy4R](#AccessEddy4R)
- [2.3 Alternative methods](#AlternativeMethods) 


<a name="InstallDocker"></a>

# 2.1 Install Docker

To work with the eddy4R–Docker image, you first need to sign up for an 
account at <a href="https://hub.docker.com/" target="_blank">DockerHub</a>. 

For more information on using Docker, 
consider reading through the content from CyVerse's Container Camp's 
<a href="https://cyverse-container-camp-workshop-2018.readthedocs-hosted.com/en/latest/docker/dockerintro.html" target="_blank"> Intro to Docker</a>. 

This section provides information about installation of docker on different operating systems:

- [RHEL / CentOS 7.1](#RHEL)
- [Windowns](#Windowns)


<a name="RHEL"></a>

## RHEL / CentOS 7.1


- Docker requires [RHEL / CentOS kernel version 3.10.0-229 or newer](https://docs.docker.com/engine/installation/linux/rhel/)
- follow the Docker [installation instructions](https://docs.docker.com/engine/installation/linux/rhel/)
	- installation via yum
	- add Docker group
	- add Docker to autostart


<a name="Windowns"></a>

## Windows 


- follow the Docker [installation instructions](https://docs.docker.com/toolbox/toolbox_install_windows/)
	- prior to "Step 3: Verify your installation", open `cmd.exe`, type `docker-machine upgrade`, hit enter and wait until the upgrade is complete
	- continue with "Step 3: Verify your installation"

[[Go back to the top of the page]](#PageTop)

<a name="AccessEddy4R"></a>

# 2.2 Access eddy4R

There different ways that you can access eddy4R package. This section provides following info to user:

- [Run Rstudio in a Docker container](#RDocker)
- [Run Rstudio with access to the host file system](#RHostFile)
- [Manage Docker Containers](#ManageDockerContainer)

<a name="RDocker"></a>

## Run Rstudio in a Docker container

- sign-up at [DockerHub](https://hub.docker.com/)
- send an Email with your DockerHub username to eddy4R team [eddy4R.info@gmail.com](mailto:eddy4R.info@gmail.com) and request to be added to the DockerHub repository "eddy4r"  
- open a Shell (in Linux) or the Docker Quickstart Terminal (in Windows)
- log into your DockerHub account with your DockerHub username (all lowercase, not Email!) and password:

		docker login 
- start an interactive [Rstudio Server](https://www.rstudio.com/products/rstudio/) session with access to eddy4R functions and workflows:

		docker run -d -p 8787:8787 stefanmet/eddy4r-deve:v0.0.8

- in Linux, the IP address of the Docker host `MY-IP-ADDRESS` is simply `localhost`, and in Windows `MY-IP-ADDRESS` is determined from opening `cmd.exe`, typing `docker-machine ip default`, and hitting enter
- open a web-browser and log into the Rstudio Server session, with `MY-IP-ADDRESS` replaced by the IP address of the Docker host:

		address: http://MY-IP-ADDRESS:8787
		username: rstudio
		password: rstudio

- [rocker-org/rocker](https://github.com/rocker-org/rocker/wiki/Using-the-RStudio-image) provides additional information on the use of Rstudio in Docker


[[Go back to the top of this section]](#AccessEddy4R)

[[Go back to the top of the page]](#PageTop)

<a name="RHostFile"></a>

## Run Rstudio with access to the host file system

- rocker-org/rocker provides overviews on [sharing files with a host machine](https://github.com/rocker-org/rocker/wiki/Sharing-files-with-host-machine), [saving data](https://github.com/rocker-org/rocker/wiki/How-to-save-data) and [managing users](https://github.com/rocker-org/rocker/wiki/managing-users-in-docker) in Docker

### Linux  
- in this example, `/FIUdata/IPT_data/dynamic/WG_SCI/docker/deve/v0.0.8_SERC_20170305-1` is the folder location in the host file system (origin), and `/home/$USER/eddy` is the corresponding folder location in the Docker container (target) 
- these folder locations can be modified by the user as needed/appropriate
- Docker runs as superuser, and in order to ensure consistent file ownership and permissions, it is important to keep track of the Linux `$USER` and `$UID`
- start the Rstudio session with access to the host file system and user information:      

		docker run -d -p 8787:8787 -v /FIUdata/IPT_data/dynamic/WG_SCI/docker/deve/v0.0.8_SERC_20170305-1:/home/$USER/eddy -e USER=$USER -e USERID=$UID stefanmet/eddy4r-deve:v0.0.8

- open a web-browser and log into the Rstudio Server session, with `MY-IP-ADDRESS` replaced by the IP address of the Docker host, and `MY-USER-NAME` replaced by your user name on the host machine (e.g., smetzger):

		address: http://MY-IP-ADDRESS:8787
		username: MY-USER-NAME
		password: rstudio

- workflows located on the host file system such as examples `flow.turb.tow.neon.dock.r` and `flow.erf.dock.r` can now be executed, where the home directory in the Docker container `~` refers to `/home/$USER`:

		source("~/eddy/flow/flow.turb.tow.neon.dock.r")
		source("~/eddy/flow/flow.erf.dock.r")

### Windows  
- in this example, `/c/Users/smetzger/docker-data` is the folder location in the host file system (origin), and `/home/rstudio/smetzger/eddy` is the corresponding folder location in the Docker container (target) 
- these folder locations can be modified by the user as needed/appropriate, but it should be noted that by default only the Windows `C:\users` folder [can be shared with Docker](https://github.com/boot2docker/boot2docker/issues/846)
- start the Rstudio session with access to the host file system:      

		docker run -d -p 8787:8787 -v /c/Users/smetzger/docker-data:/home/rstudio/smetzger/eddy stefanmet/eddy4r-deve:v0.0.8

- open a web-browser and log into the Rstudio Server session, with `MY-IP-ADDRESS` replaced by the IP address of the Docker host:

		address: http://MY-IP-ADDRESS:8787
		username: rstudio
		password: rstudio

[[Go back to the top of this section]](#AccessEddy4R)

[[Go back to the top of the page]](#PageTop)


<a name="ManageDockerContainer"></a>

## Manage Docker containers
- open a Shell (in Linux) or the Docker Quickstart Terminal (in Windows)
- determine running Docker containers

		docker ps

- a new interactive Rstudio session can only be started after a Rstudio session currently running on port 8787 is terminated, with `NAME` being the namesake entry provided by `docker ps`:

		docker kill NAME   

[[Go back to the top of this section]](#AccessEddy4R)

[[Go back to the top of the page]](#PageTop)

<a name="AlternativeMethods"></a>

# 2.3 Alternative methods

Instead of using eddy4R in Dockerized Rstudio, one can also elect not to use Docker, or not to use Rstudio. This section introduce alternative methods:

- [Intall R, Rstudio, eddy4R](#InstallR)
- [Call external instruction file without Rstudio](#CallWOR)


<a name="InstallR"></a>

## Intall R, Rstudio, eddy4R
Users who elect not to use Docker can follow the guide below to access eddy4R package.

eddy4R is written in the [**R language for statistical computing**](http://www.r-project.org/) and utilizes several third-party code packages. Consequently, R, the integrated development environment Rstudio, the eddy4R packages as well as their package dependencies need to be installed.


In the following, installation sequences for Red Hat Enterprise Linux (RHEL) / Community Enterprise Operating System (CentOS) 7.1 and Windows 7 with R version >= 3.2.3 are provided. If deviating from these versions and recommendations, results must be verified thoroughly to ensure their correctness.  


Please ensure to have super user rights in Linux or Administrator rights in Windows when performing the installation steps, as otherwise not a global, but a user-specific installation directory is used.

### RHEL / CentOS 7.1

#### Prepare operating system and install R

- in a shell, become super user:

		sudo su

- to install the Extra Packages for Enterprise Linux (EPEL), follow the guide [**here**](http://www.tecmint.com/how-to-enable-epel-repository-for-rhel-centos-6-5/):  

	     wget http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
	     rpm -ivh epel-release-7-5.noarch.rpm

- continue with updates and installations:

		yum update
		yum install libxml2-devel geos geos-devel java netcdf netcdf-devel 
		yum install gtk2-devel ImageMagick-devel gtk+ gtk+-devel screen firefox proj proj-devel 
		yum install R

#### Install eddy4R

- open R as super user:

		sudo R

- log into Github, [**generate an access token**](https://github.com/settings/tokens) with the scope "repo" (Full control of private repositories) checked, and copy it to the clipboard

- for our private Github repository the authentication token needs to be set as environmental variable, by executing the following line with MyAccessToken replaced by the actual token that you just copied to the clipboard from Github:

		Sys.setenv(GITHUB_PAT = "MyAccessToken")  

- run the eddy4R installation script:

		source("https://www.dropbox.com/s/6kiiehesiuozzl8/flow.inst.R?dl=1")  

- exit R, it will ask you whether you want to save your workspace, you can confirm with "n":

		quit()

#### Install and configure Rstudio Server

- follow guide [**here**](http://www.rstudio.com/products/rstudio/download-server/), type in the shell:

	    sudo apt-get install gdebi-core
	    wget https://download2.rstudio.org/rstudio-server-0.99.896-amd64.deb
	    sudo gdebi rstudio-server-0.99.896-amd64.deb

- stop being super user:

		exit

[[Go back to the top of this section]](#AlternativeMethods)

[[Go back to the top of the page]](#PageTop)

### Windows 7

#### Prepare operating system

- download and install the [**most recent R-version**](http://cran.r-project.org/bin/windows/base/)

- change permissions of folder C:\Program Files\R\R-version\library into writeable

#### Install Rstudio

- follow guide [**here**](http://www.rstudio.com/products/rstudio/download/)    
  
#### Install packages within Rstudio

- start Rstudio as administrator: Start -> Programs -> Rstudio -> right-click -> Run as administrator

- log into Github, [**generate an access token**](https://github.com/settings/tokens) with the scope "repo" (Full control of private repositories) checked, and copy it to the clipboard

- for our private Github repository the authentication token needs to be set as environmental variable, by executing the following line in Rstudio with MyAccessToken replaced by the actual token that you just copied to the clipboard from Github:

		Sys.setenv(GITHUB_PAT = "MyAccessToken")  

- run the eddy4R installation script in Rstudio:

		source("https://www.dropbox.com/s/6kiiehesiuozzl8/flow.inst.R?dl=1")  

- restart Rstudio

### Using eddy4R

- now you can use the functions contained in eddy4R to create your own workflows just like with any other R-package

- in addition, eddy4R workflow templates such as a standard eddy-covariance flux processing or environmental response function processing are available

- please see our [**section 3.x Developers guide**](https://github.com/NEONScience/NEON-FIU-algorithm/wiki/3.x-Developers-guide) for accessing these workflow templates and modifying them for your purposes   

[[Go back to the top of this section]](#AlternativeMethods)

[[Go back to the top of the page]](#PageTop)


<a name="CallWOR"></a>

## Call external instruction file without Rstudio

For the users who want to use Docker for batch processing, it is possible to use the eddy4r Docker image without the Rstudio graphical interface.

- open a Shell (in Linux) or the Docker Quickstart Terminal (in Windows)
- the following examples are for Linux, but can be simplified for Windows following the preceding sections
	- the `Rscript` command, applied to an R-instruction file `flow.turb.tow.neon.dock.r` located at `/home/$USER/eddy/flow/`, runs in the foreground and provides standard R command line output for supervision:

			docker run --rm -it -v /FIUdata/IPT_data/dynamic/WG_SCI/docker/deve/v0.0.8_SERC_20170305-1:/home/$USER/eddy -e USER=$USER -e USERID=$UID stefanmet/eddy4r-deve:v0.0.8 Rscript /home/$USER/eddy/flow/flow.turb.tow.neon.dock.r

		- the `Rscript` command can also be used with the same R-instruction file `flow.turb.tow.neon.dock.r`, but located at a URL such as `https://www.dropbox.com/s/0yi4v3gvye1bnr2/flow.turb.tow.neon.dock.r?dl=1` ([additional info](https://github.com/HenrikBengtsson/Wishlist-for-R/issues/24)):
	
				docker run --rm -it -v /FIUdata/IPT_data/dynamic/WG_SCI/docker/deve/v0.0.8_SERC_20170305-1:/home/$USER/eddy -e USER=$USER -e USERID=$UID stefanmet/eddy4r-deve:v0.0.8 Rscript -e "source('https://www.dropbox.com/s/0yi4v3gvye1bnr2/flow.turb.tow.neon.dock.r?dl=1')"

		- here an additional example for a different R-instruction file:
	
				docker run --rm -it -v /FIUdata/IPT_data/dynamic/WG_SCI/docker/deve/v0.0.8_SERC_20170305-1:/home/$USER/eddy -e USER=$USER -e USERID=$UID stefanmet/eddy4r-deve:v0.0.8 Rscript -e "source('https://www.dropbox.com/s/94mkenkb4v93mm6/flow.erf.dock.R?dl=1')"

	- the `R CMD BATCH` command applied to the same R-instruction file runs in the foreground without command line output, but occupies the shell:

			docker run --rm -it -v /FIUdata/IPT_data/dynamic/WG_SCI/docker/deve/v0.0.8_SERC_20170305-1:/home/$USER/eddy -e USER=$USER -e USERID=$UID stefanmet/eddy4r-deve:v0.0.8 R CMD BATCH /home/$USER/eddy/flow/flow.turb.tow.neon.dock.r

		- the `R CMD BATCH` command can also be run in the background in Dockers "detached" mode, returning the shell to the user:
	
				docker run -d -v /FIUdata/IPT_data/dynamic/WG_SCI/docker/deve/v0.0.8_SERC_20170305-1:/home/$USER/eddy -e USER=$USER -e USERID=$UID stefanmet/eddy4r-deve:v0.0.8 R CMD BATCH /home/$USER/eddy/flow/flow.turb.tow.neon.dock.r

- **attention: the instruction file needs to explicitly load and attach R-package "methods" via library**(methods)
	- the default behavior for `Rscript` (and apparently `R CMD BATCH`) [omits R-package "methods"](https://stat.ethz.ch/R-manual/R-devel/library/utils/html/Rscript.html) 
	- this breaks calls to any packages depending on "methods", e.g. splus2R::colMins would stop with error "...could not find function "is"…"

[[Go back to the top of this section]](#AlternativeMethods)

[[Go back to the top of the page]](#PageTop)








