Welcome to SageWorks,

**Note:** This onboarding procedure will be optimized going forward. Right now it's a bit clunky and all users are cautioned that the SageWorks software is currently in ALPHA mode. Please join our [Discord](https://discord.gg/WHAJuz8sw8) for questions and issues.

If you'd like help with initial set up (AWS Accounts, Roles, etc) please feel free to contact us via [Discord](https://discord.gg/WHAJuz8sw8) or email [sageworks@supercowpowers.com](mailto:sageworks@supercowpowers.com) and the SCP team will provide **free** setup and support for new SageWorks users.

## Onboarding SageWorks to your AWS Account
- Create a S3 bucket for SageWorks
- Create a 'SageWorks-Execution-Role' under your AWS Account.
   - `AWSGlueServiceRole`
   - `AmazonSageMakerFullAccess`
   - Read/Write to S3 bucket created above (see details at bottom of page)
- Assign members of the data science team 'assume-role' privileges under 'Trust Relationships'
  - If you need more info see 'AWS Role Details' below
- Copy the SageWorks Configuration file
  - `mkdir ~/.config/sageworks`
  - `cp sageworks/config/sageworks_config.ini ~/.config/sageworks/.`
- Edit the configuration file to set the values for your AWS Account

## Redis
In the config file above you can specific any Redis DB or just spin up a local one
- docker run --name my_redis -p 6379:6379 redis
- docker start my_redis

## Installing SageWorks
To follow along with the 'Getting Started' video below you will need to start the SageWorks AWS Dashboard Web Interface
- Clone this repository (https://github.com/SuperCowPowers/sageworks)
- Install SageWorks into your Python VirtualENV (Python 3.10 or newer is required)
  ```
  cd sageworks
  pip install -e .
  cd applications/aws_dashboard
  python aws_dashboard.py
  ```

## AWS Account Setup Check
After setting up SageWorks config/AWS Account you can run this test/checking script. If the results end with `INFO AWS Account Clamp: AOK!` you're in good shape. If not feel free to contact us on [Discord](https://discord.gg/WHAJuz8sw8) and we'll get it straightened out for you :)

```
❯ cd src/sageworks/aws_service_broker/
❯ python aws_account_check.py
<lot of print outs for various checks>
2023-04-12 11:17:09 (aws_account_check.py:48) INFO AWS Account Clamp: AOK!
```

## SageWorks-ExecutionRole Details
This provides details on setting up the `SageWorks-ExecutionRole`. Please contact us for support if you have questions/issues, you can also reach us on [Discord](https://discord.gg/WHAJuz8sw8) for questions and advice on using SageWorks within your organization.

- Make a new role called `SageWorks-ExecutionRole`
- Attach Policy `AWSGlueServiceRole`
- Attach Policy `AmazonSageMakerFullAccess`
- Add Customer Inline Policy `SageWorksArtifactsS3FullAccess` 
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:*",
                "s3-object-lambda:*"
            ],
            "Resource": [
                "arn:aws:s3:::<sageworks_s3_bucket>"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:*",
                "s3-object-lambda:*"
            ],
            "Resource": [
                "arn:aws:s3:::aws-athena-query-results*"
            ]
        }
    ]
}
```

Here's a screenshot example
<img width="1068" alt="Screenshot 2023-04-17 at 2 10 19 PM" src="https://user-images.githubusercontent.com/4806709/232599313-d6864a7a-3370-483e-a357-73cd6244c9cb.png">


The Trust Relationship for the SageWorks-ExecutionRole should look like

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "sagemaker.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        },
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::<account-id>:user/<name-of-user-thats-going-to-use-sageworks>"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```
if you have more than one user using SageWorks (which is normal/good).. just repeat the bottom section below for each new user
