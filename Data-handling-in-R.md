# Importing Data into R

R can read data from multiple formats like CSV, Excel, and JSON.

---

## Reading CSV
```R
data <- read.csv("datasets/sample.csv")
head(data)

##Reading Excel
R
library(readxl)
data <- read_excel("datasets/sample.xlsx")
head(data)

##Reading JSON
R
library(jsonlite)
data <- fromJSON("datasets/sample.json")
print(data)