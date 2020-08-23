## What is WSL2?
Windows Subsystem for Linux (WSL) is a Linux kernel running directly on Windows 10. This allows users to install one of the Linux distributions directly on their Windows machine (most typically Ubuntu, but see [Microsoft Store](https://www.microsoft.com/en-us/search/shop/apps?q=Linux) for more). You can than use a full Linux environment and install software in it. WSL2 was released on May 2020 as a feature update with Windows 10 2004 (aka Win Version 10.0.19041 Build 19041). WSL2 is much faster and better than the original WSL1 released in 2016.

    
## Enable WSL2 
See the official Microsoft instructions on [how to install WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10). WSL2 is compatible with the Home, Pro, or Server editions of Windows but not Windows 10 S.   
   

## Get Linux (Ubuntu 20.04)
You can now open Microsoft Store and search for a Linux distribution, we recommend getting Ubuntu. At this time, the most stable recent version is Ubuntu 20.04 LTS. Once you double click on the Ubuntu icon, you will need to set up a username and password, and then you can start working in Linux right away.
    
## Make sure you you are using WSL2, not WSL1
If you had WSL1 installed, you can convert a Linux installation to WSL2:
First open a command line terminal in Windows and check the installed Linux distros 
`wsl -l -v`  
```
  NAME                   STATE           VERSION
* Ubuntu-20.04           Running         1
  docker-desktop         Stopped         2
  docker-desktop-data    Stopped         2
```

Set the Distribution you want to version 2: `wsl --set-version Ubuntu-20.04 2`.   
Then check again the version shows 2. `wsl -l -v`  
```
  NAME                   STATE           VERSION
* Ubuntu-20.04           Running         2
  docker-desktop         Stopped         2
  docker-desktop-data    Stopped         2
```
If you see the message `WSL 2 requires an update to its kernel component` you will need to download the latest WSL2 kernel [here](https://docs.microsoft.com/en-us/windows/wsl/wsl2-kernel). Then you can convert existing distros to WSL2.


## Get MobaXterm
This is not required, but if you are on Windows, chances are you need a decent terminal handler with X11 server. MobaXterm has everything you need for free, including the X11 server. I have used it for years and its a great gem. You can use it in commercial environments as well, as long as you install your own copy (no admin should install it for you). You can MobaXterm at https://mobaxterm.mobatek.net/.


## Install R
First, make sure the system has up to date packages:
```
sudo apt update
sudo apt upgrade -y
```
Then, use the these commands to install R and several dependencies:

```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
sudo add-apt-repository 'deb https://cloud.r-project.org/bin/Linux/ubuntu focal-cran40/'
sudo apt install -y r-base r-base-core r-recommended r-base-dev gdebi-core build-essential libcurl4-gnutls-dev libxml2-dev libssl-dev
```


## Install RStudio
You need RStudio only for better graphic visualization of R processes. If you don't need a graphic interface skip this and go to the next step.  


Rstudio comes in two flavors: RStudio Desktop and RStudio Server. You can install whichever you like, even both of them. 

### RStudio Desktop
RStudio Desktop open a full window of RStudio, but for this to happen you need an X11 server on Windows, and proper settings in Linux to send the signal towards the Windows' X11 server. MobaXterm has an integrated X11, so you don't need anything else (just make sure it is on in the green X). We than follow the instructions from [here](https://github.com/rstudio/rstudio/issues/6760), which worked fine for me:
```
sudo apt install -y libnss3
echo "export DISPLAY=\"\$(/sbin/ip route | awk '/default/ { print \$3 }'):0\"" >> ./.bashrc
wget https://s3.amazonaws.com/rstudio-ide-build/desktop/bionic/amd64/rstudio-1.3.1075-amd64.deb
sudo apt install -y ./rstudio-1.3.1075-amd64.deb
```
Now type `rstudio` in the Linux terminal and you should see the GUI.

### RStudio Server
RStudio Server does not need an X11 server. It serves a web page which you simply access from your browser in Windows.
```
wget https://rstudio.org/download/latest/stable/server/bionic/rstudio-server-latest-amd64.deb
sudo gdebi rstudio-server-latest-amd64.deb
sudo rstudio-server start
```
Now you can just open your browser and go to http://localhost:8787/. The username and password are the same you set when installing the Linux distro. More detailed instructions on this installation [here](https://support.rstudio.com/hc/en-us/articles/360049776974-Using-RStudio-Server-in-Windows-WSL2).
    

## Install ANTsR
From the R terminal (or RStudio if you are using it), first install devtools:
```
install.packages('devtools')
```
Then install ANTsR. This will install in series ITKR->ANTsRCore->ANTsR and will take a long time:
```
devtools::install_github('ANTsX/ANTsR')
```
You can simply try loading ANTsR to make sure is installed `library(ANTsR)`.   
Finally, install a couple of packages that will allow you to display brain images using ANTsR:
```
install.packages(c('pixmap','misc3d'))
```

## Faster processing
R uses certain libraries to do fast math operations. These libraries are called BLAS and LAPACK. Turns there are better variants of these libraries out there, such as OpenBLAS, which can do math operations 10x faster. Here is how you install OpenBLAS:
```
sudo apt-get install libopenblas-base
```
To switch between OpenBLAS and existing system libraries you select among the options that appear with:
```
 sudo update-alternatives --config libblas.so.3-x86_64-linux-gnu
  Selection    Path                                                     Priority   Status
------------------------------------------------------------
* 0            /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3   100       auto mode
  1            /usr/lib/x86_64-linux-gnu/blas/libblas.so.3               10        manual mode
  2            /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3   100       manual mode
```
Testing R running with OpenBLAS:
```
> system.time({ x <- replicate(5e3, rnorm(5e3)); tcrossprod(x) })
   user  system elapsed
 11.183   0.642   4.892
```
Now R running with system libraries:
```
> system.time({ x <- replicate(5e3, rnorm(5e3)); tcrossprod(x) })
   user  system elapsed
 76.573   0.459  77.052

```
OpenBLAS not is 10x-15x faster, and seems to parallelize some processing, too.
More discussions on speeding up math operations in R can be found [here](http://brettklamer.com/diversions/statistical/faster-blas-in-r/), [here](https://www.r-bloggers.com/for-faster-r-use-openblas-instead-better-than-atlas-trivial-to-switch-to-on-ubuntu/), and [here](https://csantill.github.io/RPerformanceWBLAS/).

## What about Freesurfer, FSL, ANTs?
You can check [the original Wiki page](https://github.com/ANTsX/ANTsR/wiki/Installing-ANTsR-in-Windows-10-(along-with-FSL,-Rstudio,-Freesurfer,-etc).) which has some links. In principle, you should simply follow the instructions given by each software. WSL2 can be thought of as a regular linux machine. 