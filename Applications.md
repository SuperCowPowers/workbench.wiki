# SageWorks: Applications
The SageWorks Workbench is all about rapid prototyping of domain specific applications. 

## Artifact Viewer
This application is for general usage and gives 'single pane of glass' visibility into the AWS Services that underpin the SageWorks Classes. Even in the prototype below we can see that SageWorks automatically tags and tracks the inputs of all artifacts providing 'data provenance' for all steps in the AWS modeling pipeline. 

<img width="1447" alt="Screenshot 2023-03-31 at 2 16 36 PM" src="https://user-images.githubusercontent.com/4806709/229222245-59e342c1-7254-47de-a453-268448643143.png">

## Start up locally
We're going to have an AWS Stack for this but for now

```
cd sageworks/applications/aws_dashboard
python aws_dashboard.py
```
Open your browswer to http://http://localhost:8080/


