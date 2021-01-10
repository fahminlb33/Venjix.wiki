Triggers define how Venjix will react to a new data being recorded into
it's system. When a new data is recorded, you can process the newly
added data to invoke a Telegram bot notification or to invoke webhook
action.

![](images/triggers.png)

In the triggers page you can create a trigger to invoke Telegram or webhook
when a specific data is received on a particular sensor. You can also
control on how to handle sequential events by checking the checkbox and
setting up the `TriggerCooldown` property on `settings.json`.
