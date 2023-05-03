After Onboarding SageWorks to your AWS Account [AWS Onboarding](Onboarding-SageWorks-to-AWS) you are now ready to have your Data Science team start doing Science!

## SSO Set up the AWS CLI/Python Usage
If you haven't already setup your local/laptop with an AWS PROFILE/SSO User then please see our guide
[AWS SSO Setup](https://github.com/SuperCowPowers/sageworks/wiki/SSO-Users-and-Group-Setup#sso-setup-for-command-linepython-usage).

**Note:** That you only need to do this setup once and then you're ready to go from then on.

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

## Redis (Optional)
SageWorks uses an OPTIONAL Redis database as a temporal cache to minimize AWS Service calls if you have access to a Redis database set that in your `~/.config/sageworks_config.ini`. You can also spin up a local docker image super easy but again this is optional, it will make SageWorks more responsive in many case but is not required.

```
docker -d run --name my_redis -p 6379:6379 redis
docker start my_redis
```


