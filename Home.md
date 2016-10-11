The freedom to sell the software for any price.
The freedom to prevent users from using the software for undesirable purposes.
The freedom to restrict access to the source code for the software.

* setwd("<>")
* data <- read.csv("<file>")

* names(data)
* data[1:2,]
* nrow(data)
* data[nrow(data)-1:0,]
* data$Ozone[47]
* table(is.na(data$Ozone))
* summary(data$Ozone)
* mean(data$Ozone,na.rm = TRUE)
* mean(data$Solar.R[data$Ozone > 31 & data$Temp > 90], na.rm = TRUE)
* mean(data$Temp[data$Month == 6])
* max(data$Ozone[data$Month == 5], na.rm = TRUE)

