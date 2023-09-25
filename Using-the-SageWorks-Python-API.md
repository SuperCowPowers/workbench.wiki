After Onboarding SageWorks to your AWS Account [AWS Onboarding](Onboarding-SageWorks-to-AWS) you are now ready to have your Data Science team start doing Science!

## SSO Set up the AWS CLI/Python Usage
Note: There's no special setup for SageWorks. If you already have this setup/working, you can skip. If you haven't already setup your local/laptop with an AWS PROFILE/SSO User then please see our guide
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

## Set the SageWorks Artifacts Bucket ENV Var
Note: You may want to put this ENV var in your ~/.bashrc or ~/.zshrc or Windows Environments
```
export SAGEWORKS_BUCKET=mycompany-sageworks-bucket (or whatever this bucket is called)
```

## Using SageWorks Tutorials
- [Notebook: SageWorks Pipeline](https://nbviewer.jupyter.org/github/SuperCowPowers/sageworks/blob/main/notebooks/ML_Pipeline_with_SageWorks.ipynb) Building an AWS® ML Pipeline from start to finish.
- [Video: Coding with SageWorks](https://drive.google.com/file/d/1iO7IuQtTYdx4BtQjxv9lI1aVJ2ZcAo43/view?usp=sharing) Informal coding + chatting while building a full ML pipeline.

## Redis (Optional)
SageWorks uses an OPTIONAL Redis database as a temporal cache to minimize AWS Service calls if you have access to a Redis database set that ENV Var
```
export REDIS_HOST=<your redis host>
```

You can also spin up a local docker image super easy but again this is optional, it will make SageWorks more responsive but is not required.

```
docker run --name my-redis -d redis
```


