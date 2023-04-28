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
   
  Note: If you need a 'new' email just add +\<whatever\> to it `bob+whatever@gmail.com`
- Add a new User with permissions that allows AWS Stack creation (admin)

## New Account (without AWS Organizations: a bit harder)
- Goto: https://aws.amazon.com/free and hit the big button 'Create a Free Account'
- Enter email and the account name you'd like (anything is fine)
   
  Note: If you need a 'new' email just add +\<whatever\> to it `bob+whatever@gmail.com`
- You'll get a validation email and go through the rest of the Account setup procedure
- Add a new User with permissions that allows AWS Stack creation (admin)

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
  S3_BUCKET=s3://FILL_IN_S3_BUCKET
  SAGEWORKS_ROLE=SageWorks-ExecutionRole

  [SAGEWORKS_REDIS]
  HOST=localhost
  PORT=6379
  PASSWORD=
  ```

## SageWorks uses AWS Python CDK for Deployments into AWS
If you don't have AWS cdk already installed you can do these steps:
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

## Redis
In the config file above you can specific any Redis DB or just spin up a local one
- docker -d run --name my_redis -p 6379:6379 redis
- docker start my_redis


## AWS Account Setup Check
After setting up SageWorks config/AWS Account you can run this test/checking script. If the results ends with `INFO AWS Account Clamp: AOK!` you're in good shape. If not feel free to contact us on [Discord](https://discord.gg/WHAJuz8sw8) and we'll get it straightened out for you :)

```
❯ In the sageworks/aws_setup directory (one up from sageworks_sandbox)
❯ python aws_account_check.py
<lot of print outs for various checks>
2023-04-12 11:17:09 (aws_account_check.py:48) INFO AWS Account Clamp: AOK!
```

## Congratulations: SageWorks is now deployed to your AWS Account
If you ran into any issues with this procedure please contact us via [Discord](https://discord.gg/WHAJuz8sw8) or email [sageworks@supercowpowers.com](mailto:sageworks@supercowpowers.com) and the SCP team will provide **free** setup and support for new SageWorks users.