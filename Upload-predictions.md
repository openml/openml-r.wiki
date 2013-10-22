The predictions data.frame has to be in a certain form in order to be accepted by the server. For a classification task, this means it has to contain the following columns:
* repeat 
* fold 
* row_id     
* prediction 
* confidence.classname1
* confidence.classname2
* ...

# Compute predictions of an MLR learner for an OpenML task
The following call returns a data.frame of predictions in a way that is accepted by the server:

`predictions <- runTask(task, learner)`  

# Upload predictions to the server
    # Define the run description
    run.desc <- OpenMLRun(
      task.id = "1", 
      implementation.id = "rpart(1.0)", 
      parameter.settings = makeRunParameterList(learner))

    # Upload run description and predictions to the server
    uploadOpenMLRun(run.desc = run.desc, predictions = predictions, session.hash = hash)