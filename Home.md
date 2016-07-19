Useful Scripts:

`  library(plyr)`
  `library(dplyr)`
  `library(tidyr)`


  `# Time Benchmarks -----------------------------------------------------------------`

  `dataset.names = c("BEE")`
  `algorithm = c("randomforest", "PamR", "GLM", "SVM", "party", "xgboost")`
  `rep_num = c(1:10)`
  `directory = getwd()`


  `grid = expand.grid(dataset.names, algorithm, rept = sprintf("%02d", rep_num), seq(0, 1, 0.1))`
  `grid = cbind("id" = tidyr::unite(grid, id, Var1:Var4, sep = "_"))`
  `after.fs = NULL`

  `benchmarks = plyr::dlply(grid, .(id), .fun = function(x){`
    `temp = try(readRDS(file = paste0(directory,"/",x$id,".rds")))`
    `if(class(temp) != "try-error"){`
      `temp = unlist(as.numeric(temp$benchmarks$time))`
    `}`
  `}, .progress = "text")`

  `results = data.frame(time = unlist(benchmarks))`
  `saveRDS(results, "./time_benchmarks.rds")`


  `# Performance Benchmarks -----------------------------------------------------------------`

  `# dataset.names = c("BEE")`
  `# algorithm = c("randomforest", "PamR", "GLM", "SVM", "party", "xgboost")`
  `# rep_num = c(1:10)`
  `# directory = getwd()`


  `# grid = expand.grid(dataset.names, algorithm, rept = sprintf("%02d", rep_num), seq(0, 1, 0.1))`
  `# grid = cbind("id" = tidyr::unite(grid, id, Var1:Var4, sep = "_"))`
  `# after.fs = NULL`

  `benchmarks = plyr::dlply(grid, .(id), .fun = function(x){`
    `temp = try(readRDS(file = paste0(directory,"/",x$id,".rds")))`
    `if(class(temp) != "try-error"){`
      `temp = temp$HoldoutPerfMerged`
    `}`
  `}, .progress = "text")`

  `saveRDS(benchmarks, "./performance_benchmarks.rds")`


  `# Importance benchmarks -----------------------------------------------------------------`

  `# dataset.names = c("BEE")`
  `# algorithm = c("randomforest", "PamR", "GLM", "SVM", "party", "xgboost")`
  `# rep_num = c(1:10)`
  `# directory = getwd()`


  `# grid = expand.grid(dataset.names, algorithm, rept = sprintf("%02d", rep_num), seq(0, 1, 0.1))`
  `# grid = cbind("id" = tidyr::unite(grid, id, Var1:Var4, sep = "_"))`
  `# after.fs = NULL`

  `benchmarks = plyr::dlply(grid, .(id), .fun = function(x){`
    `temp = try(readRDS(file = paste0(directory,"/",x$id,".rds")))`
    `if(class(temp) != "try-error"){`
      `temp = temp$MeanFeatureTable`
    `}`
  `}, .progress = "text")`

  `saveRDS(benchmarks, "./feature_benchmarks.rds")`
