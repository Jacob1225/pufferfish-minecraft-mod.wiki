This page is to explain the process in linking a jira story to a branch in github. Before starting, ensure that you are setup with jira and to the github repository.

1) Create a jira story. This can be done on the kanban board. 

2) Within the jira story, click on "Create Branch" 

![image](https://user-images.githubusercontent.com/61843888/162639028-8fdd9b8a-e5a6-4c13-8ec2-e7acb3207454.png)

3) Copy the corresponding command which includes "git checkout", and paste it into your gitbash terminal. This will checkout the branch, and the developer can start modifying the codebase under this branch.

4) When ready to push the new changes, publish this branch to github, then create a pull request. Automatically, the jira will be linked to the github repository under the name of the jira story.