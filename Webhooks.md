Webhooks allows you to connect Venjix to other web services to extend
Venjix notification capability. Currently Venjix only supports sending
HTTP GET, POST, and PUT request with JSON body.

## What is it?

Basically by using webhooks you can create a HTTP request to other web
services. For example you want to notify your IoT device for example
to reduce the room temperature when it's too hot. Or you want to save
the data to Google Sheet.

To get this you can use webhooks.

## IFTTT Example

To give you a better example, I'll use IFTTT as an example. IFTTT is a
service that provides an event based online apps orchestration. It also
supports webhook as input.

### Register IFTTT Webhook

1. Register at [IFTTT](https://ifttt.com/).
2. Open [IFTTT Webhook Maker's](https://ifttt.com/maker_webhooks/) page.
3. Click on the Documentation button.
4. You'll get your webhook key, keep it for later.

### Create Webhook

1. Open Venjix > Webhook.
2. Fill in the form like this:

![](images/webhooks-create.png)

Field | Value | Description
------|-------|-------------
Method | POST | HTTP verb
URI format | `https://maker.ifttt.com/trigger/{event name}/with/key/{key}` | Absolute URI to IFTTT webhook. Fill in your event name (anything) and key
Body format | `{ "value1": "{{mysensor}}" }` | The message to be sent to IFTTT. For example we'll use value from `mysensor`

Save the webhook and go to trigger menu to use this webhook. See [Triggers](https://github.com/fahminlb33/Venjix/wiki/Triggers)
for more information on how to setup a trigger.

### Create IFTTT Applet

1. Open IFTTT.
2. Create a new applet.
3. Search for Webhook.
4. Type in your event name, then click Continue.
5. Search for your action, for example Twitter (you might need to
authenticate your Twitter account).
6. Select post a tweet.
7. Add `value1` to tweet body.
8. Save the applet.

Now, every time the trigger is executed, this webhook will be executed
and the `value1` will be posted to your Twitter.