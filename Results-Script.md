```
library(plyr)
library(dplyr)
library(ggplot2)
library(tidyr)
library(pheatmap)
library(RColorBrewer)
# Read in files --------------------------------------------------------------------
feature_benchmarks = readRDS(file = "../feature_benchmarks.rds")
time_benchmarks = readRDS(file = "../time_benchmarks.rds")
performance_benchmarks = readRDS(file = "../performance_benchmarks.rds")
# Feature Benchmarks -----------------------------------------------------------------------
# IMPORTANT NOTE - features are chosen by the FS algorithm but a model is then created at the
# next step for each algorithm with those features. Feature tables extracts THAT information
# on how important it is over the different algorithms even after feature selection. Generally
# it holds stable at that point.

# Manipulate into format - need to retain list name features
# Remove NULL elements of lists
feature_benchmarks = feature_benchmarks[!sapply(feature_benchmarks, is.null)]
# Line below is ranking check
#View(tidyr::spread(feature_benchmarks2$ALO_GLM_01_0.2, algorithm, Importance) %>% mutate_each(funs(rank(.)), 2:9))
# Appending list name as column
feature_benchmarks = lapply(names(feature_benchmarks), results = feature_benchmarks, function(x, results){
  x = cbind(x, data.frame(results[[x]]))
  return(x)
})
# Merging into single massive data.frame
feature_benchmarks = plyr::ldply(feature_benchmarks)
# Splitting into new columns for summarisation
feature_benchmarks = tidyr::separate(feature_benchmarks4, x, sep = "_", c("dataset", "fs_algorithm", "repeat", "cutoff"))
# Grouping and summarisation
feature_benchmarks = feature_benchmarks %>%
  group_by(dataset, fs_algorithm, cutoff, feature) %>%
  summarise(importance = mean(Importance))
# Long format results
feature_benchmarks_long = dlply(feature_benchmarks, .(dataset, cutoff))
# Wide format results
feature_benchmarks_wide = dlply(feature_benchmarks, .(dataset, cutoff), .fun = function(x){
    x = tidyr::spread(x, fs_algorithm, importance, fill = 0)
})
# Making heatmaps of every AUC
# Should probably set some kind of cutoff for the data if u want to compress plots - very "boring"
pdf(paste0("heatmaps", ".pdf"), width = 7, height = 5)
for(i in 1:length(feature_benchmarks_wide)){
  pheatmap(t(as.matrix(feature_benchmarks_wide[[i]][,4:ncol(feature_benchmarks_wide[[i]])])),
           main = paste(unique(feature_benchmarks_wide[[i]]$dataset),
                        unique(feature_benchmarks_wide[[i]]$cutoff)),
           treeheight_col = 0,
           legend = F,
           fontsize_col = 0.1,
           color = brewer.pal(9,"Reds"))
}
dev.off()

# Performance Benchmarks -----------------------------------------------------------------
# Remove NULL elements of lists
performance_benchmarks2 = performance_benchmarks[!sapply(performance_benchmarks, is.null)]
performance_benchmarks2 = lapply(names(performance_benchmarks2), results = performance_benchmarks2, function(x, results){
  data = data.frame(results[[x]])
  data = data.frame(cbind(rownames(data), x, data$AUROC))
  return(data)
})
performance_benchmarks2 = plyr::ldply(performance_benchmarks2)
performance_benchmarks2 = tidyr::separate(performance_benchmarks2, x, sep = "_", c("dataset", "fs_algorithm", "repeat", "cutoff"))
performance_benchmarks2 = mutate(performance_benchmarks2, V3 = as.numeric(as.character(V3)))
colnames(performance_benchmarks2)[ncol(performance_benchmarks2)] = "AUROC"
colnames(performance_benchmarks2)[1] = "Algorithm"

performance_benchmarks2 = performance_benchmarks2 %>%
  group_by(Algorithm, dataset, fs_algorithm, cutoff) %>%
  mutate(lower = mean(AUROC)-sd(AUROC),
         upper = mean(AUROC)+sd(AUROC)) %>%
  summarise_each(funs(mean(., na.rm = T)), AUROC:upper) %>%
  mutate(cutoff = as.numeric(as.character(cutoff)))


# Figure that has line & point plot of time with 1 s.d. on each side (ribbon)
ggplot(data = performance_benchmarks2) +
  geom_point(aes(x = cutoff, y = AUROC, group = Algorithm, color = Algorithm)) +
  geom_line(aes(x = cutoff, y = AUROC, group = Algorithm, color = Algorithm)) +
  geom_ribbon(aes(ymax = upper, ymin = lower, x = cutoff, fill = Algorithm), alpha = 0.4) +
  geom_hline(yintercept = 0.713,  colour = "red") +
  facet_grid(Algorithm ~ fs_algorithm) +
  scale_x_continuous(breaks = seq(0, 1, 0.2)) +
  theme_bw() +
  ggtitle(paste0(unique(performance_benchmarks2$dataset), ": AUROC per AUC Cutoff")) +
  ylab("AUC Cutoff") +
  ylab("AUROC") +
  theme(axis.text.x = element_text(angle = 270, hjust = 1))

# Same as above but with different faceting
ggplot(data = performance_benchmarks2) +
  geom_point(aes(x = cutoff, y = AUROC, group = Algorithm, color = Algorithm)) +
  geom_line(aes(x = cutoff, y = AUROC, group = Algorithm, color = Algorithm)) +
  geom_ribbon(aes(ymax = upper, ymin = lower, x = cutoff, fill = Algorithm), alpha = 0.4) +
  facet_grid(. ~ fs_algorithm) +
  scale_x_continuous(breaks = seq(0, 1, 0.2)) +
  theme_bw() +
  ggtitle(paste0(unique(performance_benchmarks2$dataset), ": AUROC per AUC Cutoff")) +
  ylab("AUC Cutoff") +
  ylab("AUROC") +
  theme(axis.text.x = element_text(angle = 270, hjust = 1))





# Time Benchmarks -----------------------------------------------------------------
# Need time units
# additional extraction to be added to script
# Total Time across all runs
time_benchmarks2 = data.frame(cbind(rownames(time_benchmarks), time_benchmarks$time)) %>%
  tidyr::separate(X1, c("dataset", "fsmethod", "reptition", "auc"), sep = "_") %>%
  dplyr::rename(time = X2) %>%
  dplyr::mutate(time = as.numeric(as.character(time))) %>%
  group_by(dataset, fsmethod, auc) %>%
  dplyr::summarise(time = sum(time))
# Similar but looks at mean and SD
time_benchmarks3 = data.frame(cbind(rownames(time_benchmarks), time_benchmarks$time)) %>%
  tidyr::separate(X1, c("dataset", "fsmethod", "reptition", "auc"), sep = "_") %>%
  dplyr::rename(time = X2) %>%
  dplyr::mutate(time = as.numeric(as.character(time))) %>%
  group_by(dataset, fsmethod, auc) %>%
  mutate(lower = mean(time)-sd(time),
         upper = mean(time)+sd(time)) %>%
  summarise_each(funs(mean(., na.rm = T)), time:upper) %>%
  mutate(auc = as.numeric(auc))




# Figure 1
ggplot(data = time_benchmarks2, aes(x = auc, y = time, fill = fsmethod)) +
  geom_bar(stat="identity") +
  facet_grid(. ~ fsmethod) +
  theme_bw()


# Figure that has line & point plot of time with 1 s.d. on each side (ribbon)
ggplot(data = time_benchmarks3) +
  geom_point(aes(x = auc, y = time, group = fsmethod, color = fsmethod)) +
  geom_line(aes(x = auc, y = time, group = fsmethod, color = fsmethod)) +
  geom_ribbon(aes(ymax = upper, ymin = lower, x = auc, fill = fsmethod), alpha = 0.4) +
  facet_grid(. ~ fsmethod) +
  scale_x_continuous(breaks = seq(0, 1, 0.2)) +
  theme_bw() +
  ggtitle(paste0(unique(time_benchmarks3$dataset), ": Time per AUC Cutoff")) +
  ylab("AUC Cutoff") +
  ylab("Time (minutes)") +
  theme(axis.text.x = element_text(angle = 270, hjust = 1))
```