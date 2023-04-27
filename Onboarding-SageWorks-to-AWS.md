Welcome to SageWorks,

**Note:** This onboarding procedure only needs to be done so that SageWorks can interact and deploy into your AWS Account.

**Note2:** We're optimizing this process, right now it's a bit clunky and all users are cautioned that the SageWorks software is currently in ALPHA mode. Please join our [Discord](https://discord.gg/WHAJuz8sw8) for questions and issues.

If you'd like help with initial set up (AWS Accounts, Roles, etc) please feel free to contact us via [Discord](https://discord.gg/WHAJuz8sw8) or email [sageworks@supercowpowers.com](mailto:sageworks@supercowpowers.com) and the SCP team will provide **free** setup and support for new SageWorks users.

## Two main options when using SageWorks
1. Spin up a new AWS Account for the SageWorks Stacks
2. Deploy SageWorks Stacks into your existing AWS Account

We recommend doing 1. as it allows a 'sandbox' environment for SageWorks, allows you to track costs, and just basically be a lot more nimble. If you have lots of data, nightly glue jobs, etc already set up then you might choose option 2.

## New Account (with AWS Organizations: easy)
- If you already have an AWS Account you can activate the AWS Identity Center/Organization functionality.
- Now go to AWS Organizations page and hit 'Add an AWS Account' button
- Once the new account is created add a new User (see below)

## New Account (without AWS Organizations: a bit harder)
- Goto: https://aws.amazon.com/free and hit the big button 'Create a Free Account'
- Enter email and the account name you'd like (anything is fine)
   Note: If your email is associated with another AWS Account just add +<foo> to it `bob+foo@gmail.com`
- You'll get a validation email and go through the rest of the Account setup procedure

### Add a new User with IAM Identity Center
- Type Identity in the Search Box
- Hit Enable Orange Button (if you need to)
- Add an SSO USER (TBD Instructions here)

## Onboarding SageWorks to your AWS Account
- Pulling down the SageWorks Repo
  ```
  git clone https://github.com/SuperCowPowers/sageworks.git
  ```
- Install SageWorks into your Python Environment (Python 3.10 or newer is required)
  ```
  cd sageworks
  pip install -e .
  ```

## Changing Configuration
- Copy the SageWorks Configuration file
  ```
  mkdir -p ~/.config/sageworks
  cp config/sageworks_config.ini ~/.config/sageworks/.
  ```
- Edit the configuration file to set the values for your AWS Account
  ```
  > vi ~/.config/sageworks/sageworks_config.ini
  [SAGEWORKS_AWS]
  AWS_ACCOUNT_FOR_DEPLOY=FILL_IN_AWS_ACCOUNT
  S3_BUCKET=s3://FILL_IN_S3_BUCKET
  SAGEWORKS_ROLE=SageWorks-ExecutionRole

  [SAGEWORKS_REDIS]
  HOST=localhost
  PORT=6379
  PASSWORD=
  ```

## SageWorks uses AWS Python CDK for Deployments into AWS
  ```
  [Mac] brew install node 
  [Linux] sudo apt install npm
  npm install -g aws-cdk
  ```

## Deploying the SageWorks Sandbox into your AWS Account

  ```
  <activate your AWS Account that's used for SageWorks deployment, needs permissions to build new STACKS>
  cd sageworks/aws_setup/sageworks_sandbox
  cdk bootstrap
  cdk synth
  cdk deploy
  ```



## Old Instructions
- Create a S3 bucket for SageWorks
- Create a 'SageWorks-ExecutionRole' under your AWS Account.
   - See [SageWorks ExecutionRole Details](#sageworks-executionrole-details)

## Download/Clone SageWorks Repository and Install SageWorks
- Clone this repository (https://github.com/SuperCowPowers/sageworks)
  ```
  git clone https://github.com/SuperCowPowers/sageworks.git
  ```
- Install SageWorks into your Python Environment (Python 3.10 or newer is required)
  ```
  cd sageworks
  pip install -e .
  ```



## Redis
In the config file above you can specific any Redis DB or just spin up a local one
- docker -d run --name my_redis -p 6379:6379 redis
- docker start my_redis

## AWS Profile
Before running SageWorks scripts/UI/Python API you'll need to have an AWS Profile setup. If you've already got one you can skip this section.

This needs to be filled in with details 


## AWS Account Setup Check
After setting up SageWorks config/AWS Account you can run this test/checking script. If the results ends with `INFO AWS Account Clamp: AOK!` you're in good shape. If not feel free to contact us on [Discord](https://discord.gg/WHAJuz8sw8) and we'll get it straightened out for you :)

```
❯ cd src/sageworks/aws_service_broker/
❯ python aws_account_check.py
<lot of print outs for various checks>
2023-04-12 11:17:09 (aws_account_check.py:48) INFO AWS Account Clamp: AOK!
```

## Running the SageWorks AWS Dashboard Web Interface
  ```
  cd applications/aws_dashboard
  python aws_dashboard.py
  ```

## SageWorks-ExecutionRole Details
This provides details on setting up the `SageWorks-ExecutionRole`. Please contact us for support if you have questions/issues, you can also reach us on [Discord](https://discord.gg/WHAJuz8sw8) for questions and advice on using SageWorks within your organization.

- Make a new role called `SageWorks-ExecutionRole`
- Select the 'AWS Service' as the trusted entity type
- Under Use Case select 'Lambda' as the choice
- In Add Permissions
  - Lookup the `AWSGlueServiceRole` Policy
     - Select it in the list
  - Clear the Search and Lookup the `AmazonSageMakerFullAccess` Policy
     - Select it in the list
  - Now Create a Policy
  - Hit the JSON Tab to open the Editor
  - Paste the following policy into Editor and replace the <sagework_s3_bucket> tag with your S3 bucket 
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
- Hit the GREEN 'Next Tags' button
- Hit the BLUE 'Next Review' button
- For the Policy Name you can use whatever you want but we suggest `SageWorksArtifactsS3FullAccess`
- You can skip the rest and now hit the BLUE 'Create Policy' button
- Now that the new Policy has been created you can go back to the Add Role browser tab and add that policy.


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
