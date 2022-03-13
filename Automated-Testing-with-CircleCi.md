The major benefits of testing are felt when they run in an automated environment that can identify bugs before damaging code changes are merged. In this project, CircleCi and github have been linked to protect key branches from damaging code.


### _**Github Status Checks & CircleCi Workflows**_

Github has a very useful feature called status checks, which can be added into branch protection rules. In fact, these status checks are directly related to CircleCi workflows, which are automated tasks that run within the CircleCi environment and return a pass or fail status. 


_**Configuring workflows in CircleCi**_
* Workflows can be created within the config.yml file.

_View current workflows in config.yml:_

![image](https://user-images.githubusercontent.com/53273726/158041155-367d9495-0a23-4aef-b5f9-0ffbdbe32b90.png)

![image](https://user-images.githubusercontent.com/53273726/158041165-fc8ce881-59be-4da2-a533-27f30723f4ea.png)

* Our project’s config has two jobs, where the test job is displayed above.
* Each job executes a specific command. The test job above, finds the cached gradle dependencies and runs all the tests for the project.
* The config names the workflow build_and_test, which runs two jobs: build and test. 
* The status of each job can be seen by clicking on the specific job from the CircleCi dashboard

_View of CircleCi Jobs:_

![image](https://user-images.githubusercontent.com/53273726/158041418-7831604e-5b3e-4dd1-a27b-50a31e4fe0ec.png)

### _**Github Branch Protection Rules:**_

To make use of the CircleCi workflows in an automated fashion, our team has set up branch protection rules to execute these jobs when code is committed to github. 

* If all jobs return a successful status the commit is given a checkmark in github.
* If any of the jobs fail, the commit will be marked with a red ‘X’.
* Failing commits cannot be merged to the protected branch.

_View of branch protection rule in github:_

![image](https://user-images.githubusercontent.com/53273726/158041632-6dac6eda-8f62-46a4-9557-02ee8fc45829.png)

* The above image protects the testing/integration-tests branch.
* Our rules involve requiring that pull requests be made and approved by at least 1 member before merging any code to this branch.
* Also, this branch requires that the CircleCi test job returns a successful status before merging any code.

### _**How Do All the Pieces Fit Together?**_

1. We first link our github repository to CircleCi.
1. We create our config.yml file with the jobs and workflows to execute.
1. CircleCi runs each job on every code commit. 
1. We add github branch protection rules to specific branches (in our case main).
1. We specify which CircleCi job must succeed in order to merge code into the protected branch.
1. The pieces are now all connected and provide automated testing!




