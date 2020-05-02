## The Hard Way

When we first wrote the skill, every time one of us wanted to test changes to the skill they needed to do the following:
* Create a directory.
* Install all of the project's dependencies to that directory using pip.
* Copy the project code to the directory.
* Compress the directory into a .zip file.
* Go to the `Function Code` section of their Lambda and upload the .zip file.
* Drag [the interaction model JSON code](https://github.com/codeforboston/voiceapp311/blob/master/mycity/platforms/amazon/models/en_US.json) into the JSON editor in the `Build` tab of their skill in the [Alexa developer console](https://developer.amazon.com/alexa/console/ask).
* Build the skill in the Alexa developer console.

This is a tedious process, so we wrote a script to automate it.

## The Easy Way (once the configuration is out of the way)

[deploy_tools.py](https://github.com/codeforboston/voiceapp311/blob/master/mycity/mycity/deploy_tools/deploy_tools.py) does all the work for us as long as we have a few things taken care of first:
* Install and configure the two command line tools it uses:
    * AWS CLI [(installation instructions)](https://github.com/codeforboston/voiceapp311/wiki/Command-Line-Tools#aws-cli)
    * ASK CLI [(installation instructions)](https://github.com/codeforboston/voiceapp311/wiki/Command-Line-Tools#ask-cli) **NOTE: We are currently working with v1 of ASK CLI, so install with `npm install -g ask-cli@1`**
* Set up an environment variable called `BOSTON_INFO_SKILL_ID`, and assign to it the ID of our skill
    * To see the skill ID, click `View Skill ID` under the skill's name in the [Alexa developer console](https://developer.amazon.com/alexa/console/ask)

Once the above is complete, you should be able to upload your current project code to Lambda and upload/build the interaction model with the following command:

`python deploy_tools.py -f [your Lambda function name] -i [your Alexa skill ID]`

You can find your Lambda function name in the `Function Name` column on the [Lambda main page](https://console.aws.amazon.com/lambda/home?region=us-east-1#/functions).

This will:
* Create the zip file with all necessary project code and dependencies and upload it to Lambda.
* Upload the interaction model and build it.

> **Note:**
> You must either provide your skill ID after the `-i` flag like `-i amzn1.ask.skill.1234abc-fake-skill-hash` or define an environment variable called `BOSTON_INFO_SKILL_ID` whose value is the skill ID. If you pass the `-i` flag without a skill ID and the environment variable does not exist, the upload/build of your interaction model will fail.

If you just want to upload/build the interaction model, use:

`python deploy_tools.py -i`

If you just want to create the .zip file without uploading it, use:

`python deploy_tools.py -p`

(the .zip file will be saved in the base directory of the project)

For help:

`python deploy_tools.py -h`


<p align="right"><a href="./Installation">Back</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;<a href="./Data-Sources">Next</a></p>