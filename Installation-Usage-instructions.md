## Initial setup
1. clone the repo
`git clone https://github.com/griffithlab/saturation-mutagenesis-viz.git`
2. Download and Install [Rstudio](https://rstudio.com/products/rstudio/download/) and [R](https://www.r-project.org/) if not already available.
3. Within an R session install the required R libraries
```R
install.packages(c("shiny", "ggplot2", "reshape2", "DT", "data.table", "viridis", "roxygen2"))
```
4. The application requires specific data files to work, these should be placed within the data directory of the application, (contact the developers for these files), decompress, and place them in the aforementioned directory 
i.e. saturation-mutagenesis-viz/data
5. Within Rstudio go to File -> Open Project, and select the saturation-mutagenesis-viz.Rproj file within the App.
6. Within the R console type ```Rshiny::runApp()```