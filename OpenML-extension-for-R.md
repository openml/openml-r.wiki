With the R package "openML" (under construction) you will be able to communicate with the OpenML server in a comfortable way. 

# Download a task
`task <- downloadOpenMLTask(id = 1)`
# Authenticate at the server
If you want to upload anything to the server, you have to authenticate your identity first. Therefore, you need to be registered at openml.org. Use the following functionto get an authentication hash that is valid for one hour:

`hash <- authenticateUser(username = "your@email.com", password = "your_password")`

# Create an MLR learner and upload it to the server
    library(mlr)
    learner <- makeLearner("classif.rpart")
    impl <- createOpenMLImplementationForMLRLearner(learner, version = "1.0")
    uploadOpenMLImplementation(impl, session.hash = hash)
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