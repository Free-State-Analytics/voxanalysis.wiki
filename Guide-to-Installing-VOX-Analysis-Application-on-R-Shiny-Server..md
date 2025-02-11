This is a guide to install the application onto R Shiny Server.

1. Clone repo to local machine
1. Install package from repo (yes, most much be done) `devtools::install_github("Free-State-Analytics/voxanalysis@dev")`
1. Run `golem::add_shinyappsio_file()`
1. Deploy `app.R` to Shiny Server