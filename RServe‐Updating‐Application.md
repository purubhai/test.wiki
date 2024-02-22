Configuration for cliRserve should be done using the work account wa01070. su into this account before executing the commands in this document.

    sudo su - wa01070

Get the latest source from GitHub

    cd /apps/clir/git/cliRserve

    git pull

Stop the cliRserve process

    sudo systemctl stop cliRserve

Build and publish the latest source code

    cd /apps/clir/git/cliRserve/cliRserve

    dotnet publish -c release -r rhel.7-x64 --output /apps/clir/applications/cliRserve 

Ensure paths in appsettings.json file are correct

    nano /apps/clir/applications/cliRserve/appsettings.json

    DirectoryName:

      /apps/clir/applications/R/R-3.4.1/bin/

    Arguments:

      CMD Rserve --RS-enable-control --no-save --no-restore --RS-conf /apps/clir/configuration/Rserve.conf

    Graphics Directory:

      /apps/clir/cache/rData/charts

Start the cliRserve process

    sudo systemctl start cliRserve