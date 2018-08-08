## Installation

In order to create an Alexa skill we need to configure two main components:

1. The Alexa skill itself.

   This is done on the Amazon developers page (https://developer.amazon.com). Here you need to configure an Alexa skill, 
   allowing Alexa to understand and react to user voice commands.

2. An Amazon Web Service (AWS) lambda function to run our application logic.

   This is done on the AWS console (https://console.aws.amazon.com/lambda)

Finally, we need to connect the Alexa skill to run our lambda function when it is activated.

The following instructions will walk you through creating the Boston Data Alexa skill, a new lambda function containing the Boston Data application, and then connecting the two together.

**NOTE:** The UIs for some of the consoles used below change frequently, however the general workflow is the same.

**Before you start**

Clone this repo and navigate to the **voiceapp311/mycity/mycity/deploy_tools** directory and run the following command using Python 3:

>python deploy_tools.py -p

This will generate the lambda_function.zip archive (two levels up in the directory), which you will need later.

