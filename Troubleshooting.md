## Troubleshooting Topics

[Installation Troubleshooting](#installation-troubleshooting)

[Plot Image Generation Troubleshooting](#plot-image-generation-troubleshooting)

## Installation Troubleshooting

If installation fails on OS X with error about RODBC:  

- In Terminal, if homebrew is not installed, enter: 

```shell
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

- Install unixodbc and freetds:

```shell
brew update
brew install unixodbc
brew install freetds --with-unixodbc
```

- Create the directory and unixodbc configuration file:

```shell
mkdir ~/Library/ODBC/
nano ~/Library/ODBC/odbc.ini
```

- Paste the following:

```shell
[DEV_EXT]
Driver=/usr/local/lib/libtdsodbc.so
TDS_Version=7.3
Server=ROEFDN814Q.mayo.edu
Port = 1433
Trace = Yes
Description=CLIR extra development (academic) database.
Database=CLIR_EXT
```

- Create the file for the freetds configuration:

```shell
nano /usr/local/etc/odbcinst.ini
```

- Paste the following:

```shell
[FreeTDS]
Description     = FreeTDS for MSSQL
Driver          =
Setup           =
Driver64        = /usr/local/lib/libtdsodbc.so
Setup64         = /usr/lib64/lib/libtdsodbc.so
FileUsage = 1
```

- In Terminal enter:

```shell
DYLD_LIBRARY_PATH=/usr/local/lib
```

- In R enter: 

```r
install.packages("RODBC", type = "source")
```

- Load the RODBC package in R:

```r
library(RODBC)
```

- Check the ODBC data sources:

```r
odbcDataSources()
```

- If you do not see the database [DEV_EXT] listed, make sure no steps were missed above.

(sources: [eriqande.github.io](http://eriqande.github.io/2014/12/19/setting-up-rodbc.html) and 
          [stackoverflow.com/](http://stackoverflow.com/questions/11084173/trying-to-connect-to-an-odbc-server-using-rodbc-in-ubuntu))
          
If installation fails for other reason, or the above fix does not work, create an [issue](https://github.com/clir-project/cliR/issues). Please run the command `R CMD check .`, and include the output in your post.

## Plot Image Generation Troubleshooting

On macOS, `cairo` is required is order to generate the plots in svg format. If you do not have it installed, you will receive an error when calling the `generatePlotImage` function. It called be install via brew with the following command in terminal:

```
brew install cairo
```