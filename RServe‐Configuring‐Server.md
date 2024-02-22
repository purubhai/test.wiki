## Configure Work Account

  Contact an admin to have privileges set up for work account wa01070.

  All work should be done using this work account. su into this account before executing the commands in this document.

    sudo su - wa01070



## Install and Configure R

  Download latest R source into /apps/clir/downloads directory (directory may not exist yet).

    cd /apps/clir/downloads

    curl -O https://cloud.r-project.org/src/base/R-3/R-3.4.1.tar.gz

  Expand the downloaded archive file and change to the source directory

    tar xfz R-3.4.1.tar.gz

    cd R-3.4.1

  Run the configuration command to install R into the appropriate directory, then make and install the software. You may need to create the install's parent directories if they do not exist.

    ./configure --prefix=/apps/clir/applications/R/R-3.4.1 --enable-R-shlib --with-lapack

    make

    make install

  Run R

    /apps/clir/applications/R/R-3.4.1/bin/R

  Install Rserve

    install.packages('Rserve')

  You will be asked to choose a mirror, select 1 (0-cloud)

  Install devtools

    install.packages('devtools')

  Install the cliR package

    devtools::install_github(repo = 'clir-project/cliR', auth_token = '$AUTH_TOKEN')

  Exit R, and choose not to save the workspace

    q()


## Install dotnet core

  Install the libunwind dependency

    /shares/nfs/unixnoarch/scripts/linux/cloud/cloudSoftware install libunwind

  Download dotnet core SDK

    cd /apps/clir/downloads/

    curl -O https://download.microsoft.com/download/1/B/4/1B4DE605-8378-47A5-B01B-2C79D6C55519/dotnet-sdk-2.0.0-linux-x64.tar.gz

  Extract archive into dotnet directory

    mkdir /apps/clir/applications/dotnet

    cp /apps/clir/downloads/dotnet-sdk-2.0.0-linux-x64.tar.gz /apps/clir/applications/dotnet

    cd /apps/clir/applications/dotnet

    tar xfz dotnet-sdk-2.0.0-linux-x64.tar.gz

  Add the dotnet directory to your path permanently by editing your `.profile` file.

    nano ~/.profile

  Paste the following at the end of the file:

    export PATH=$PATH:/apps/clir/applications/dotnet/


## Configure GitHub Permission 

  (source https://help.github.com/articles/connecting-to-github-with-ssh/)

  Generate an ssh key for the server. Use the email address associated with your GitHub account.

    ssh-keygen -t rsa -b 4096 -C "your_github_login@example.com"

  Do not enter a passphrase when promoted.

  Start the ssh agent

    eval "$(ssh-agent -s)"

  Add the key to the agent

    ssh-add -k ~/.ssh/id_rsa
  
  Log in to GitHub and create a new ssh key (Settings > SSH and GPG keys > New SSH key. Enter the name of the server as the key title (can be found with the `hostname` command), and paste the output of the following command as the key:

    cat  ~/.ssh/id_rsa.pub

## Install and Configure cliRserve

  Create the Rserve config file (may need to create the directory)

    nano /apps/clir/configuration/Rserve.conf

  The contents of the file should be as follows:

    remote enable

  Download the latest cliRserve source

    cd /apps/clir/git/

    git clone git@github.com:clir-project/cliRserve.git

  Build and publish source to application directory

    cd /apps/clir/git/cliRserve/cliRserve

    dotnet publish -c release -r rhel.7-x64 --output /apps/clir/applications/cliRserve 
    
  Ensure paths in appsettings.json file are correct. Also be sure that these folders exist on the server.

    nano /apps/clir/applications/cliRserve/appsettings.json

    DirectoryName:

      /apps/clir/applications/R/R-3.4.1/bin/

    Arguments:

      CMD Rserve --RS-enable-control --no-save --no-restore --RS-conf /apps/clir/configuration/Rserve.conf

    Graphics Directory:

      /apps/clir/cache/rData/charts




## Open Ports

  Open port for cliRserve process

    /shares/nfs/unixnoarch/scripts/linux/cloud/cloudPort add 5000

  Open port for Rserve processes

    /shares/nfs/unixnoarch/scripts/linux/cloud/cloudPort add 6311:6330

  For systems located in the DMZ, contact the NOC team to allow for communication between the web server and the cliRserve server on ports 5000 and 6311:6330.



## Create and Configure cliRserve service

  Create the cliRserve unit file. The contents of the file should be as follows:

    [Unit]
    Description=cliRserve


    Wants=network.target
    After=network.target


    [Service]
    User=wa01070
    Group=wa01070
    Nice=5
    KillMode=control-group
    SuccessExitStatus=0 1

    WorkingDirectory=/apps/clir/applications/cliRserve/
    ExecStart=/apps/clir/applications/cliRserve/cliRserve --urls http://*:5000


    [Install]
    WantedBy=multi-user.target

  Contact an admin and ask them to put this file in the following location:

    /etc/systemd/system/cliRserve.service

  Also ask them to enable the service, reload the daemons, and grant sudo access to the work account for

    sudo systemctl start|stop|status cliRserve