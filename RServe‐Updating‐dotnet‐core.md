Changes on the server should be made using the work account wa01070. su into this account before executing the commands in this document.

    sudo su - wa01070

Download dotnet core SDK (link will change with each version)

    cd /apps/clir/downloads/

    curl -O https://download.microsoft.com/download/1/B/4/1B4DE605-8378-47A5-B01B-2C79D6C55519/dotnet-sdk-2.0.0-linux-x64.tar.gz

  Archive previous version by changing the directory name (use version number as appropriate)

    mv /apps/clir/applications/dotnet /apps/clir/applications/dotnet_v2.0


  Extract archive into dotnet directory (use correct file name)

    mkdir /apps/clir/applications/dotnet

    cp /apps/clir/downloads/dotnet-sdk-2.0.0-linux-x64.tar.gz /apps/clir/applications/dotnet

    cd /apps/clir/applications/dotnet

    tar xfz dotnet-sdk-2.0.0-linux-x64.tar.gz