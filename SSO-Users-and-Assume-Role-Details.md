# Integrating AWS Single Sign-On (SSO) with IAM Roles

AWS Single Sign-On (SSO) simplifies access management for AWS services and resources. This document outlines the process for configuring AWS SSO users to assume an IAM role, which includes setting up a trust relationship and assigning permission sets.

## Trust Relationship for IAM Roles
To allow AWS SSO users to assume an IAM role, the role must trust the AWS SSO service. This trust is established through a trust policy attached to the IAM role.

### Creating a Broad Trust Policy for the SageWorks-ExecutionRole
This is a **Broad** Trust Policy will allow all users of your AWS Account the ability to assume the SageWorksExecutionRole. 

**Note:** If you have SSO users they will need to have their 'permission set' allow them to assume the SageWorksExecutionRole, see below for more details.
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::<AWS-ACCOUNT-ID>:root"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}
```
### Creating a SSO Group specific Trust Policy for the SageWorks-ExecutionRole
This will set up a group specific Policy for SSO Users.

**Note:** The group will have to have a 'permission set' that allow them to assume the SageWorksExecutionRole, see below for more details.

Obviously replace and **\<AWS-ACCOUNT-I\D>** and **\<GROUP-NAME\>** with your AWS specific account and SSO group name.
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::<AWS-ACCOUNT-ID>:root"
            },
            "Action": "sts:AssumeRole",
            "Condition": {
                "ArnLike": {
                    "aws:PrincipalArn": "arn:aws:iam::<AWS-ACCOUNT-ID>:role/aws-reserved/sso.amazonaws.com/*/AWSReservedSSO_<GROUP-NAME>_*"
                }
            }
        }
    ]
}
```


## Permission Sets for AWS SSO Groups

Permission sets define the permissions that users and groups have when they access AWS resources through AWS SSO. For a user to assume an IAM role, their permission set must include permissions to assume that role.

### Example Permission Set for Role Assumption

The following JSON structure illustrates a permission set that grants a user the ability to assume a specific IAM role:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "sts:AssumeRole",
            "Resource": "arn:aws:iam::*:role/SageWorks-ExecutionRole"
        }
    ]
}
```

# Role Assumption Process
This is just general documentation about how the AWS Role Assumption Process works. There's nothing specific to SageWorks but we wanted our users to be informed about what's happening underneath the AWS 'hood'.

The process for an AWS SSO user to assume an IAM role is as follows:

1. Log in via AWS SSO: The user logs into the AWS account through the AWS SSO portal.
1. Assume Role with SSO: The user attempts to assume an IAM role that has been set up with a trust relationship to AWS SSO.
1. Trust Policy Validation: AWS checks the IAM role's trust policy to confirm it trusts the AWS SSO service or the specific SSO role the user has assumed.
1. Permission Set Validation: AWS then confirms the user has the sts:AssumeRole permission for the IAM role within their assigned permission set.
1. Role Assumption: If the trust policy and permission set allow it, the user assumes the IAM role and is granted the associated permissions.

# Summary
To successfully integrate AWS SSO with IAM roles, it's essential to configure both the trust policy of the IAM role and the permission sets of the AWS SSO users. Accurate configuration ensures that only authorized SSO users can assume the specified IAM roles, maintaining security while simplifying access management.