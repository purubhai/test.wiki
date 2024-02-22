## Install Options

- [Install from GitHub with devtools](#install-from-github-with-devtools)
- [Build from Dockerfile](#build-from-dockerfile) 
- [Pull the Docker Container](#pull-the-docker-container)

## Install from GitHub with devtools

- If `devtools` is not installed in your library, run the following command in R:

```r
install.packages('devtools')
```

- With `devtools` installed, execute the following command in R<sup>1</sup>:

```r
devtools::install_github(repo = 'clir-project/cliR', auth_token = '$AUTH_TOKEN')
```

- Launch the cliR library in R:

```r
library(cliR)
```

<sup>1</sup> You will have to generate a Personal Access Token to clone the `cliR` repository. You can do this on the **[Personal access tokens](https://github.com/settings/tokens)** page in your Github settings. Give the token full control of private repositories.

## Build from Dockerfile

- From the directory where you have the Dockerfile saved, execute the following in your terminal<sup>1</sup>:

```
docker build --no-cache=true -t mcdjork/clir .
```

- After the container is built, you can run the container's terminal by executing the following command:

```shell
docker run -t -i mcdjork/clir /bin/bash
```

<sup>1</sup> Removing the `--no-cache=true` flag from the command will speed up the build dramatically (after the first time). When you remote into the container, you may want to do a GitHub pull to ensure you have the latest `cliR` code.

## Pull the Docker Container

- Login in to your docker hub account in terminal:

```shell
docker login -u="$DOCKER_USERNAME" -p="$DOCKER_PASSWORD"
```

- Execute the following:

```shell
docker pull mcdjork/clir latest
```

- After the container is pulled, you can run the container's terminal by executing the following command:

```shell
docker run -t -i mcdjork/clir /bin/bash
```