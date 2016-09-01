# SendTextMessageAsync 

Sends text message to user

## Parameters

* **_long_** userId - user ID , user id for whom message is sent
* **_string_** text - text of message

## Result

A text message sent to the user

## Example

`public async Task SendMessage(long userId, Message message)
{
    if (message.Attachment == null)
        await _api.SendTextMessageAsync(userId, message.Text);
}`