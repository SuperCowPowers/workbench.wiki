After Onboarding SageWorks to your AWS Account [AWS Onboarding](Onboarding-SageWorks-to-AWS) you are now ready to have your Data Science team start doing Science!

## Python Setup: Virtual Environments
SageWorks requires Python 3.10 or higher. PyEnv is great but feel free to use any Python Environment (Anaconda, VirtualEnv, PyEnv) that you'd like.
   - [Pyenv](https://github.com/pyenv/pyenv)
   - [VirtualEnv](https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/)
   - [Anaconda](https://www.anaconda.com/)

## Installing SageWorks
```
pip install sageworks
```

## Edit SageWorks Config
Note: If you do not have this config file, just create a new one and make sure it matches your SageWorks/AWS account setup.
```
> vi ~/.config/sageworks/sageworks_config.ini
[SAGEWORKS_AWS]
S3_BUCKET=s3://FILL_IN_S3_BUCKET
SAGEWORKS_ROLE=SageWorks-ExecutionRole

[SAGEWORKS_REDIS]
HOST=FILL_IN_REDIS_HOST
PORT=6379
PASSWORD=
```

## Using SageWorks Tutorials
- [Notebook: SageWorks Pipeline](https://nbviewer.jupyter.org/github/SuperCowPowers/sageworks/blob/main/notebooks/ML_Pipeline_with_SageWorks.ipynb) Building an AWS® ML Pipeline from start to finish.
- [Video: Coding with SageWorks](https://drive.google.com/file/d/1iO7IuQtTYdx4BtQjxv9lI1aVJ2ZcAo43/view?usp=sharing) Informal coding + chatting while building a full ML pipeline.

## Extra Stuff
SageWorks uses Redis as a temporal cache to minimize AWS Service calls, at part of the initial SageWorks setup your 'AWS Person' probably set up a Redis instance.

## Redis
In the config file above you can specific any Redis DB or just spin up a local one
- docker -d run --name my_redis -p 6379:6379 redis
- docker start my_redis


