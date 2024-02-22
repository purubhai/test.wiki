## Running Unit Tests

- Install the `devtools` package in R if it is not already present in your library:

```r
install.packages('devtools')
```

- In R, execute the following command in the project base directory:

```r
devtools::test()
```

## Generating Unit Test Documentation

- In R, run the following command:

```r
cliR::generateTestDocumentation()
```

- When the process completes, the `html` files will be located in the project's subdirectory `tests/testthat`.