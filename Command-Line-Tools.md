## AWS CLI

1. install `aws cli` using `pip install awscli --upgrade --user` (Linux)
2. Make sure an [IAM](https://console.aws.amazon.com/iam/home) user is created and has access to AWS services.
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

## ASK CLI