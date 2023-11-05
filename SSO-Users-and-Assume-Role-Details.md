# Integrating AWS Single Sign-On (SSO) with IAM Roles

AWS Single Sign-On (SSO) simplifies access management for AWS services and resources. This document outlines the process for configuring AWS SSO users to assume an IAM role, which includes setting up a trust relationship and assigning permission sets.

## Trust Relationship for IAM Roles

To allow AWS SSO users to assume an IAM role, the role must trust the AWS SSO service. This trust is established through a trust policy attached to the IAM role.

### Creating a Trust Policy for an IAM Role

The IAM role's trust policy must specify the AWS SSO service or federated users as a trusted entity. Below is an example trust policy that trusts a SAML provider for AWS SSO:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "_comment": "Allow AWS SSO users authenticated via SAML to assume the role.",
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::<ACCOUNT_ID>:saml-provider/<SSO_SAML_PROVIDER>"
      },
      "Action": "sts:AssumeRoleWithSAML",
      "Condition": {
        "StringEquals": {
          "SAML:aud": "https://signin.aws.amazon.com/saml"
        }
      }
    },
    {
      "_comment": "Allow IAM users within the AWS account to assume the role (specify individuals for tighter control)",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<ACCOUNT_ID>:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}

```

Replace `<ACCOUNT_ID>` with your AWS account ID and `<SSO_SAML_PROVIDER>` with the identifier for your SSO SAML provider.

## Permission Sets for AWS SSO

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
      "Resource": "arn:aws:iam::<ACCOUNT_ID>:role/<ROLE_NAME>"
    }
  ]
}
```


Replace <ACCOUNT_ID> with your AWS account ID and <ROLE_NAME> with the name of the IAM role that you want SSO users to assume.

# Role Assumption Process
The process for an AWS SSO user to assume an IAM role is as follows:

1. Log in via AWS SSO: The user logs into the AWS account through the AWS SSO portal.
1. Assume Role with SSO: The user attempts to assume an IAM role (<ROLE_NAME>) that has been set up with a trust relationship to AWS SSO.
1. Trust Policy Validation: AWS checks the IAM role's trust policy to confirm it trusts the AWS SSO service or the specific SSO role the user has assumed.
1. Permission Set Validation: AWS then confirms the user has the sts:AssumeRole permission for the IAM role within their assigned permission set.
1. Role Assumption: If the trust policy and permission set allow it, the user assumes the IAM role and is granted the associated permissions.

# Conclusion
To successfully integrate AWS SSO with IAM roles, it's essential to configure both the trust policy of the IAM role and the permission sets of the AWS SSO users. Accurate configuration ensures that only authorized SSO users can assume the specified IAM roles, maintaining security while simplifying access management.