---
id: cloud-setup-aws
title: Amazon Web Services (AWS)
---


# Creating your AWS Account for the GlueOps Platform

To have the GlueOps Platform you need a single AWS account that will be dedicated to the deployment. We recommend creating an AWS sub account, also known as a member account. This requires you setup an AWS Organization which will own all your accounts. By using an AWS Organization you can easily create dozens of AWS sub accounts. We won't go into great detail on how to do this as this is very AWS specific but if you need help just reach out to the GlueOps team and we can provide you with additional guidance for your use case.


:::info
For each cluster you deploy with the GlueOps platform, you must provide a separate AWS account.
:::

Follow the step-by-step guide below to:
- Verify your AWS accounts and increase service quotas
- Give GlueOps access to the account


## Verifications and Service Quotas

Depending on your cluster size the GlueOps Platform will need at least 32 vCPU's. To help make it easier to get service quotas we recommend verifying your accounts immediately after account creation. These vCPU's (roughly 6) will be used to deploy the GlueOps Platform Control Plane and the remainder will be used for either your own applications or to provide temporary capacity for security fixes and upgrades.

### Phone verification

1. Login to your AWS Sub/member account and open a [Support Case](http://aws.amazon.com/support).
2. Choose **Account and Billing Support.**
3. For **Type**, select **Account.**
4. For **Category**, select **Activation.**
5. In the **Case description** section, provide a date and time when you can be reached.
6. In the **Contact options section**, select **Chat** for **Contact methods**
7. Choose **Submit.**

### Payment Verification (Setting a default payment method)

1. Login to your AWS Sub/member account
2. Follow the directions as outlined on the [AWS Documentation](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/manage-payment-method.html#manage-designate-default)
   
:::info
Adding the default should have no direct impact on any consolidated Organizational Billing that you may have setup. Since this is a sub account all your bills should still aggregate to the root account. So if you have invoice billing, this should have no impact to that. However, it's always best to check with your AWS account representative on your particular situation.
:::

### Service Quotas

1. Login to the AWS Sub/member account
2. Ensure you are in the region that you want the cluster deployed in.
3. For each quota listed below, follow the steps outlined on the [AWS site to request a quota increase](https://docs.aws.amazon.com/servicequotas/latest/userguide/request-quota-increase.html)

Quotas to increase:

|  Quota name | Minimum Required  |
|---|---|
| Running On-Demand Standard (A, C, D, H, I, M, R, T, Z) instances  | 32 vCPU |


:::info
The more applications you have the large these numbers may need to be. Please consult with the GlueOps team for your specific use case.
:::

## Giving GlueOps access

GlueOps gets into your account through an IAM role. There are no users to create, and no access keys to share.

:::caution
The role has the `AdministratorAccess` policy, so GlueOps can manage everything in the account. That's why it must be an account dedicated to the GlueOps Platform.
:::

1. Send the GlueOps team the 12-digit ID of your AWS Sub/member account. They will send you back a command to run.
2. Login to the AWS Sub/member account as an administrator. **Don't use your organization's management account.**
3. Open [AWS CloudShell](https://console.aws.amazon.com/cloudshell/home) and paste in the command.
4. Check what it is going to do:
   - The account it shows is your AWS Sub/member account.
   - The AWS account it gives access to is the one [published by GlueOps](https://github.com/GlueOps/aws-customer-access#glueops-aws-account).
5. If both are right, answer `y`. If not, answer `n` and contact the GlueOps team. Nothing changes until you answer `y`.

The command downloads and runs a script. To read it first, or to see how to remove GlueOps' access later, see [aws-customer-access](https://github.com/GlueOps/aws-customer-access).

:::info
If you already gave GlueOps an access key for this account, agree on a time with the GlueOps team before you run the command, because GlueOps immediately loses the ability to manage your cluster with that key.

The key itself still has administrator access to your account. Once GlueOps confirms that the new access works, [remove the old user and key](https://github.com/GlueOps/aws-customer-access#remove-the-old-user-and-key).
:::

## Retrieving values

By completing the above steps, you should have verified your AWS accounts, and the script should have printed two values:
- Role ARN
- External ID

Send both to the GlueOps team. They are not passwords, so you don't need a secret-sharing service. GlueOps will confirm that the access works before deploying your cluster.
