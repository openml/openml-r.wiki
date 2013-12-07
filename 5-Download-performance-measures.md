The server computes several performance measures (metrics) for every run that is uploaded and stores these. This makes it possible to easily compare your results to the results of others who have worked on the same task. 

# Download run results
To download the results of one of your own runs, you have to know the corresponding run id, which is returned by `uploadOpenMLRun`. With the following call, you get all stored metrics:


```r
run_results <- downloadOpenMLRunResults(run_ul)
```

```
## Downloading file: C:/Users/Dom/Desktop/Hiwi-Job/r.wiki/get_run_718202.xml from:
##   http://expdb.cs.kuleuven.be/expdb/api/?f=openml.run.get&run_id=718202
```

```r
run_results@metrics
```

```
##                                          value
## RAMHours                                     0
## kappa                         0.59046374918354
## kb_relative_information_score  31.850289290891
## mean_absolute_error           0.19298245614035
## mean_prior_absolute_error     0.45703241153732
## predictive_accuracy           0.80701754385965
## prior_entropy                 0.93925472073116
## relative_absolute_error       0.42225113858165
## root_mean_prior_squared_error 0.47727135002787
## root_mean_squared_error       0.43929768510698
## root_relative_squared_error   0.92043590104733
```


# Download task results
To download all the results of a task, you only have to know the task ID. 


```r
task_results <- downloadOpenMLTaskResults(id = 4)
```

```
## Downloading file: C:/Users/Dom/Desktop/Hiwi-Job/r.wiki/results_task_4.xml from:
##   http://expdb.cs.kuleuven.be/expdb/api/?f=openml.task.evaluations&task_id=4
```

```r
task_results
```

```
## 
## ** Task Information **
## Task ID              ::  4
## Task Name            ::  Task 4: labor - Supervised Classification
## Task Type ID         ::  1
## Input Data           ::  4
## Estimation Procedure ::  10-fold Crossvalidation
## 
## ** Metrics **
##              implementation root_mean_prior_squared_error  kappa
## 718198 classif.JRip(0.4-18)                        0.4773 0.7208
## 718199 classif.JRip(0.4-18)                        0.4773 0.6846
## 718200 classif.JRip(0.4-18)                        0.4773 0.6494
## 718201 classif.JRip(0.4-18)                        0.4773 0.6410
## 718202 classif.rpart(4.1-1)                        0.4773 0.5905
##        relative_absolute_error RAMHours prior_entropy predictive_accuracy
## 718198                  0.2687        0        0.9393              0.8772
## 718199                  0.3071        0        0.9393              0.8596
## 718200                  0.3455        0        0.9393              0.8421
## 718201                  0.3455        0        0.9393              0.8421
## 718202                  0.4223        0        0.9393              0.8070
##        mean_prior_absolute_error root_relative_squared_error
## 718198                     0.457                      0.7343
## 718199                     0.457                      0.7850
## 718200                     0.457                      0.8326
## 718201                     0.457                      0.8326
## 718202                     0.457                      0.9204
##        mean_absolute_error root_mean_squared_error
## 718198              0.1228                  0.3504
## 718199              0.1404                  0.3746
## 718200              0.1579                  0.3974
## 718201              0.1579                  0.3974
## 718202              0.1930                  0.4393
##        kb_relative_information_score
## 718198                         40.90
## 718199                         38.64
## 718200                         36.38
## 718201                         36.38
## 718202                         31.85
```


----------------------------------------------------------------------------------------------------------------------
Jump to:   
[1 Introduction](https://github.com/openml/r/wiki/1-Introduction)  
[2 Download a task](https://github.com/openml/r/wiki/2-Download-a-task)  
[3 Upload an implementation](https://github.com/openml/r/wiki/3-Upload-an-implementation)  
[4 Upload predictions](https://github.com/openml/r/wiki/4-Upload-predictions)  
5 Download performance measures
