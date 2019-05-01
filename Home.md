# rbayes

Pooled MMM using RStan.

Disclaimer - this package is still in development. Features will be improved and bugs fixed in due course. If you want to get involved, please let [me](mailto:nick.rhodes@annalect.com) know!

## Installation

To install the rbayes package:
```
#!r
auth_user="username"
password="password"
repo = "nick-annalect/rbayes"

devtools::install_git(paste0("https://",auth_user,"@bitbucket.org/",repo,".git"),
            credentials = git2r::cred_user_pass(auth_user, password))
```

## Example

```
#!r
library(tidyverse)
library(rbayes)

model_data <- rbayes::demo_dataset

y <- "Sales"
variables <- c("Media",
               "Seasonality",
               "CCI",
               "Competitor") %>% variable_grid

model <- rbayes::bayesmodel(model_data,
                            y,
                            variables)

# View model fit
model$plots$fit

# View coefficient distributions:
model$plots$coeffs$Seasonality

# Get decomp
model$decomp

# View variable coefficient convergence
model %>% trace_plot("Seasonality")
```

## Media transformations

```
#!r
variables <- c("Media",
               "Seasonality",
               "CCI",
               "Competitor") %>% variable_grid
variables$transformation[1] <- "media"

model <- rbayes::bayesmodel(model_data,
                            y,
                            variables)

# View media transformation distributions:
model$plots$adstocks
model$plots$denominators

# View trace plots
model %>% trace_plot("Media")
```