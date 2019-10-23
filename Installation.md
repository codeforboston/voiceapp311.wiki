### Installation Overview

In order to create an Alexa skill we need to configure two main components: 
1. The Alexa skill itself.
 
   This is done on the Amazon developers page (https://developer.amazon.com). 
   Here you need to configure an Alexa skill, allowing Alexa to understand 
   and react to user voice commands.
2. An Amazon Web Service (AWS) lambda function to run our application logic. 

   This is done on the AWS console (https://console.aws.amazon.com/lambda)
   
Finally, we need to connect the two, allowing our Alexa skill to run our lambda function when a user opens the skill or invokes one of its intents.

The following instructions will walk you through creating the Boston Info Alexa
skill, a new lambda function containing the Boston Info application, and then
connecting the two together.

**NOTE:** The UIs for some of the consoles used below change frequently, 
however the general workflow is the same.

### Before you start
Our project runs using python 3. To get started, you should set up a virtual environment. Instructions can be found [here](https://github.com/codeforboston/voiceapp311/wiki/Setting-Up-Python-Virtual-Environment). 

Clone this repo and navigate to the **voiceapp311/mycity/mycity/deploy_tools**
directory and run the following command using Python 3:
```
python deploy_tools.py -p
```
This will generate the lambda_function.zip archive (two levels up in the
directory), which you will need later.

### Part 1: Amazon Developer
1. Go to the Amazon developers page (https://developer.amazon.com) and log in.
2. Create a new **Alexa Skill** and name it Boston Info.
3. In the **Choose a model** section, choose **Custom** and choose **Create skill**.
   Leave everything else as is, click **Save** at the bottom, then **Next**.
4. Choose _Start from Scratch_ instead of the pre-existing templates
4. In the **Interaction Model** section of the skill:
   * In **Invocation name** section, put **boston info**.
   * In the **JSON editor** input box, paste the contents of 
     [en_US.json](https://github.com/codeforboston/voiceapp311/blob/master/mycity/platforms/amazon/models/en_US.json).
   * Leave the **Slot Types** section blank.
   * Click **Save model**
5. At the bottom of the left hand column, click "**PERMISSIONS**"
   * Click the switch next to "**Device Address**" to request device address permissions.
   * Click the switch next to "**Location Services**" to request device location permissions.
5. Click **Build Model** on the right or **Build Model** on the top.
6. Leave this tab open as you will enter information from your **Lambda** 
   function into the **Configuration** section later. 

### Part 2: AWS Lambda
1. Open a new tab and log in to AWS (https://aws.amazon.com)
2. Open a new tab and navigate to the AWS console again. Search for **IAM**:
   * Select **Roles**.
   * Select **Create role**.
   * Under **AWS service** select **Lambda**.
   * Under **Permissions** search for *basic* and you should see 
     **AWSLambdaBasicExecutionRole**. Select it.
   * Name your role **lambda_basic_execution** (it can be anything, but this is 
     the name we use).
3. Search for **Lambda** and select **Create function** (and **Author 
   from scratch**).
4. Make sure you're in **US East (N. Virginia)** region (top right) - this is the region
	for which Alexa Skill Kit is available.
5. Under **Author from scratch** info:
   * give your Lambda the name **BostonData**
   * For the runtime select **Python 3.7**
   * For the role, select **Choose existing role** and select 
     **lambda_basic_execution** (the role we created above).
6. Under **Triggers**, click **Alexa Skills Kit** from the menu on the left
   and it will appear in the empty dashed rectangle.
   * You will also need to enter the **Skill ID (also called Application ID)**. 
     This can be found on the developer.amazon.com console for your skill. 
	(go to your skill list by clicking **Your Skills**, you can see it under the skill name).
7. Click the uppermost box in the tree named **BostonData** (next to the
   orange icon) to open and modify the **Function code** section:
    * **Code entry type**: **Upload a .zip file** pulldown.
        * Click on the "upload" button, and browse to and select the
          **lambda_function.zip** archive created earlier.
    * **Runtime**: Python 3.6
    * **Handler**: lambda_function.lambda_handler
8. **Save**.

9. Set up environment variables in Lambda.
    
    * For location services, we use the ESRI ArcGIS APIs. Some of these APIs require authentication. We are currently waiting on to receive authentication information from the City of Boston. In the meantime, you can use the following two environment variables:
`ARCGIS_CLIENT_ID` = `ohV8JDNMhlt222YV` and
`ARCGIS_CLIENT_SECRET` = `baabf2fb50064f31872aa1c456aa44d0`

    * Our feedback skill currently pings the CFB Slack `mycity-feedback` channel with feedback and error messages. For this to work, you'll need to set up the following keys:
        * `SLACK_WEBHOOKS_URL`. You can get the value for this key from someone in the group (or you can create your own private channel to test on your own and use that). You can also just put a dummy value here and everything but the feedback intent should work.
        * `WHOAMI`. Set this to something to identify that it's your lambda function, such as your name, or github/slack handle. This is optional, but will default to `unknown` and that helps no one.

10. Some of our skills take a little longer to run. For local testing purposes you should increase your lambda Timeout from the default 3 seconds to 1 minute to allow for intents to finish running. The Timeout can be found in the basic settings.

11. In the upper right you'll see a **ARN**. Copy this and go back to the tab
   you have open from Part 1.

### Part 3: Amazon Developer
1. Click **Endpoint** on the left.
2. In **Endpoint** Go to **Service Endpoint Type**, select **AWS Lambda ARN** and paste the ARN 
	from part 2 into the **default region** field.
3. Leave everything else as is.

### Part 4: Test
Once you've completed Part 3, go to the **Test** tab. Here you can run sample
voice queries using the **Service Simulator**.

<p align="right"><a href="./Setting-Up-Python-Virtual-Environment">Back</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;<a href="./Deploying-Updates-to-BostonInfo">Next</a></p>