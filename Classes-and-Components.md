# Classes and Components
The SageWorks Classes are organized to work in concert with AWS Services. This page gives more details on the current classes and class hierarchies.

<img width="1000" alt="Screenshot 2023-03-10 at 8 03 29 PM" src="https://user-images.githubusercontent.com/4806709/228120651-b409d3cd-10df-4aef-b1a5-692791fc035c.png">

**SageWorks classes encapsulate, organize, and manage sets of AWS Services.**

## Class Hierarchies
- Artifacts
  - DataLoader
  - DataSource
  - FeatureSet
  - Model
  - Endpoint

- Transforms
  - DataSource to DataSource
     - Heavy 
         - AWS Glue Jobs
         - AWS EMR Serverless
     - Light
         - Local/Laptop
         - Lambdas
         - StepFunctions
  - DataSource to FeatureSet
     - Heavy/Light (see above breakout)
  - FeatureSet to FeatureSet
     - Heavy/Light (see above breakout)
  - FeatureSet to Model
  - Model to Endpoint
