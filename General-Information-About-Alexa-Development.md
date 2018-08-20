## Miscellaneous Alexa Skill Information

Below we've listed some basic vocabulary that will be useful to know when working on an Alexa skill, along with a general overview of what happens when you invoke one of an Alexa skill's intents.

### ARN (Amazon Resource Name)
From Amazon's documentation:
   >Amazon Resource Names (ARNs) uniquely identify AWS resources. We require
   >an ARN when you need to specify a resource unambiguously across all of AWS,
   >such as in IAM policies, Amazon Relational Database Service (Amazon RDS) tags,
   >and API calls.
[https://docs.aws.amazon.com/general/latest/gr/aws-arns-and-namespaces.html#arn-syntax-lambda](https://docs.aws.amazon.com/general/latest/gr/aws-arns-and-namespaces.html#arn-syntax-lambda)

Our skill will be stored in an AWS Lambda function, which we can identify by its ARN.


### Slot
Slots are used for intents that require parameters. Each slot must have:
1. a name (a string describing the slot)
2. a type (this can be a type preconfigured by Amazon or a custom type)

The preconfigured slot type for a street address is described [here](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/built-in-intent-ref/slot-type-reference#postaladdress).

Information on defining a custom slot type is available [here](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/alexa-skills-kit-interaction-model-reference#custom-slot-syntax).


### Sample Utterances
Alexa needs a list of phrases that correspond to each of our skill's intents.

We provide this in the settings for our skill in the developer console (see Part 1 of installation).

The format for the list of sample utterances is

```
[intent] [phrase]
```

The phrase may contain a reference to a slot if there is one associated with
the intent it invokes. The format for this is

```
{slot_name}
```

Example of a sample utterance:

```
SetAddressIntent my address is {Address}
```

### Lambda

Our skill will invoke an Amazon Lambda function. This is where the code that
produces a response to the Alexa voice command resides.

There are several language options for this code, including Javascript
(Node.js), Java, C#, and Python(2.7 or 3.6).

Selecting Python we are provided the following template:

```python
def lambda_handler(event, context):
    # TODO implement
    return 'Hello from Lambda'
```

The event argument is the JSON received from the Alexa platform. It contains the
intent and slot information from the voice command.


Structure of the event object:
```
  session
      sessionId: [session id],
      application
          applicationId: [application id]
      attributes: {},
      user
          userId: [user id]
      new: true
  request:
      type: [request type, e.g., IntentRequest]
      requestId: [request id]
      timestamp: [timestamp]
      intent
          name: [name of the invoked intent]
          slots:
              [slot name]
                  name: [name of the slot]
                  value: [value of the slot]
      locale: "en-US"
  version: "1.0"
```

The elements of this event object are discussed in detail at:
[https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html](https://developer.amazon.com/docs/custom-skills/request-and-response-json-reference.html).