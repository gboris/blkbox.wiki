```
#input args from bash
args <- commandArgs(trailingOnly = TRUE)

#input1 is the type of dataset (pos, neg, gen, alo, bee, vee, iiz)
input1 = args[1]

#input2 is the id of feature selection method
input2 = args[2]

#input3 is the repitition of the prior
input3 = args[3]

#input4 is the AUC cutoff
input4 = as.numeric(args[4])

# #input5 is the memory for the java, 2000m buffer for safety
# input5 = as.numeric(args[5]) - 4000
# options(java.parameters = paste0("-Xmx",input4,"m"))  exclude = "bartmachine",


#loading packages
library(methods)
library(blkbox)

options(java.parameters = "-Xmx20g")

#read data
dataset = readRDS(file = paste0("/home/borgue/BlackBoxNCV/datasets/",input1,".rds"))

#read labels
labels =  readRDS(file = paste0("/home/borgue/BlackBoxNCV/datasets/",input1,"_labels.rds"))

#ncv function
blackbox_output = blkboxNCV(data = dataset, labels = labels, Method = input2, AUC = input4)

#saving the object as rds
saveRDS(blackbox_output, file = paste0(input1,"_",input2,"_",input3,"_",input4,".rds"))

#this result can then be downloaded and the performance calculated locally once the object is reloaded into session
#then readRDS()

#datasets must be of name structure 3CHARNAME_#SAMPLES_#FEATURES.rds
#labels must be of name structure 3CHARNAME_labels.rds
```