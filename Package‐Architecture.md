## Introduction

In the interest of separating concerns within the `cliR` package, the code has been divided into four layers. A short description of each layer is described below.

## External Functions

These are the functions exported by the `cliR` package. They are the select few functions the end user needs in order to build and interact with an adjustment object. This layer was designed to expose only the necessary components of the package to the end user, and also to be compatible with [OpenCPU](https://www.opencpu.org/). Users send requests and receive responses from these function in JSON format (see [JSON Schemas](json-schemas)). This layer makes use of the [jsonlite](https://cran.r-project.org/web/packages/jsonlite/index.html) CRAN package to convert the results into R types.

## Interface

The interface layer is comprised of a single S4 reference class. Its purpose is to interpret the user requests, as well as generate responses returned to the end user. This layer also does some superficial logic as it interacts with the two components of the logic layer (calculator and charts).

## Logic

The logic layer is divided into two main sections: calculator and charts. The calculator contains the logic such as preparing data and sending that data to the core layer. The charts side of the logic layer prepares data for the core charting functions.

## Core

The lowest level layer is the core layer. Here is where the calculations and chart generation actually occur. These functions rarely if ever need to be called by the end user directly, which is why they are not exposed. If a user needs to run one of these functions, it is possible by prefacing the function calls with `cliR:::`.