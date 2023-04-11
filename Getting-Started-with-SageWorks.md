Welcome to SageWorks, a medium granularity Python API for organizing and managing your AWS Machine Learning Systems.

**Flexible and Scalable:** From laptop, to Lambda, to Step Functions, to ultra-scalable AWS/EMR (Elastic MapReduce)

**Secure and Robust:** All data/metadata is stored within your AWS account, SageWorks Python Classes/APIs that provide usability and visibility into a large set of AWS Services.

**Note:** This onboarding procedure will be optimized going forward. Right now it's a bit clunky and all users are cautioned that the SageWorks software is currently in ALPHA mode. Please contact us at [sageworks@supercowpowers.com](mailto:sageworks@supercowpowers.com) for **free** support during our Alpha development phase.

### Onboarding SageWorks to your AWS Account
- Create a S3 bucket for SageWorks
- Create a 'SageWorks-Execution-Role' under your AWS Account.
   - AWSGlueServiceRole
   - AmazonSageMakerFullAccess
   - Read/Write to S3 bucket created above
- Assign members of the data science team 'assume-role' privileges under 'Trust Relationships'
- Edit SageWorks Configuration file
  - sageworks/sageworks_config.ini

### Redis
In the config file above you can specific any Redis DB or just spin up a local one
- docker run --name my_redis -p 6379:6379 redis
- docker start my_redis

### Installing SageWorks
To follow along with the 'Getting Started' video below you will need to start the SageWorks AWS Dashboard Web Interface
- Clone this repository (https://github.com/SuperCowPowers/sageworks)
- Install SageWorks into your Python VirtualENV (Python 3.10 or newer is required)
  ```
  cd sageworks
  pip install -e .
  cd applications/aws_dashboard
  python aws_dashboard.py
  ```

## SageWorks: Getting Started Video
[SageWorks: Getting Started](https://drive.google.com/file/d/1iO7IuQtTYdx4BtQjxv9lI1aVJ2ZcAo43/view?usp=sharing): This video is an informal screen capture + chatting while I'm coding. The video demonstrates creating an entire AWS ML Pipeline, from data ingestion, to feature sets, to models and endpoints.
