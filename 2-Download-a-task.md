An OpenML task is an object that contains information on the data set, the task type (classification/regression) and the estimation procedure. A user can download a task from the OpenML server, compute predictions with an algorithm and upload this algorithm as well as the predictions. The server will then calculate many different measures and add them to the data base.

To download a certain task from the OpenML server, you need to know the task's ID. You can look for appropriate task IDs on  
http://openml.org/search. 

The following call returns an OpenML task object: 


```r
task <- downloadOpenMLTask(id = 4)
print(task)
```

```
## 
## Task ID ::  4 
## 
## Task Type ::  Supervised Classification
## 
## Task Target Feature :: class
## 
## Dataset ::  labor  (openML ID =  4, version = 1.0)
## 	Data frame with 57 rows and 17 columns
## 
## Estimation Procedure :: crossvalidation
## 	Data splits for estimation available.
## 	Parameters of the estimation procedure:
## 	 number_repeats  =  1
## 	 number_folds  =  10
## 	 percentage  =  
## 	 stratified_sampling  =  true
## Predictions ::
## 	Format = ARFF
## 	Columns:
## 		 confidence.classname  =  numeric
## 		 fold  =  integer
## 		 prediction  =  string
## 		 repeat  =  integer
## 		 row_id  =  integer
## Evaluation Measures ::
## predictive_accuracy
```


Note: You do not have to be registered at http://openml.org/ to download a task. 

----------------------------------------------------------------------------------------------------------------------
Jump to:    
[1 Introduction](https://github.com/openml/r/wiki/1-Introduction)    
2 Download a task  
[3 Upload an implementation](https://github.com/openml/r/wiki/3-Upload-an-implementation)  
[4 Upload predictions](https://github.com/openml/r/wiki/4-Upload-predictions)  
[5 Download performance measures](https://github.com/openml/r/wiki/5-Download-performance-measures)