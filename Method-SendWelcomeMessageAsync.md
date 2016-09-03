# SendWelcomeMessageAsync 

set welcome message for page

## Parameters

* **WelcomeMessage** welcomeMessage - message which will be send to user at first keep in touch with bot

## Result

A welcome message will be set to bot

## Example

`public async Task SetWelcomeMessage(WelcomeMessage welcomeMessageOfBot)
{
                await _api.SendWelcomeMessageAsync(welcomeMessageOfBot);
}`