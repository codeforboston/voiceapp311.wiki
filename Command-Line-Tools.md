## Identity and Access Manager (IAM)

In order to provide the below CLI tools access to your Lambda function, you'll need to set up a user in the [Identity and Access Manager (IAM)](https://console.aws.amazon.com/iam/home).
1. Go to the [Users section](https://console.aws.amazon.com/iam/home#/users).
2. Click `Add User`.
3. Give your user a name (it doesn't matter what, this is just used to identify it in IAM).
4. Select both options under `Access Type` (Programmatic access, AWS Management Console access).
5. In the permissions section, select `Attach existing policies directly`.
6. Select `AWSLambdaFullAccess`.
7. Review and create user.


***


## AWS CLI

1. install `aws cli` using `pip install awscli --upgrade --user` (Linux)
2. Make sure an [IAM](https://github.com/codeforboston/voiceapp311/wiki/Command-Line-Tools#identity-and-access-manager-iam) user is created and has access to AWS services.
3. Configure `aws-cli` using `aws configure`. See [here](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html) for help. We use region `us-east-1`
4. Finally, run `python deploy_tools.py -p -f BostonData`.
If everything runs well, you should see the following message:

```
Updating/uploading lambda code

<a bunch of text>

TRACINGCONFIG	PassThrough
VPCCONFIG	
DONE UPLOADING...
```
> Note: The exact output text is dependent on your AWS CLI configuration, but if you see `DONE UPLOADING` you should be ok.


***


## ASK CLI

BostonInfo uses ASK CLI to programmatically upload and build the interaction model with `deploy_tools.py`. This just automates the upload/build functions we've accessed through the [Alexa skills console](https://developer.amazon.com/alexa/console/ask) in the past.

To install the Amazon Skills Kit (ASK) command line interface, follow these instructions:
[https://developer.amazon.com/docs/smapi/quick-start-alexa-skills-kit-command-line-interface.html](https://developer.amazon.com/docs/smapi/quick-start-alexa-skills-kit-command-line-interface.html)

Prerequisites:
* You'll need to have [Node.js](https://nodejs.org) installed.
    * **[optional]** If you'd like to use a version manager for Node, [Node Version Manager (NVM)](https://github.com/creationix/nvm) is a popular choice. They don't support Windows, but do list some Windows alternatives in the ReadMe.
* [Node Package Manager (NPM)](https://www.npmjs.com/) will be installed with Node and you will use this to install ASK CLI.
* You'll also need to create a user in Amazon's [Identity and Access Manager (IAM)](https://console.aws.amazon.com/iam/home#/home). This provides ASK CLI access to your Alexa skills.

> **Note:**
> Make sure your version of ASK CLI is up to date. As of this writing (8.31.18), we are using ASK 1.4.2.
