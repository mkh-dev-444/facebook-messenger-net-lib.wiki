# Message

represent a message which sends to user

## Fields

* **_string_** Text - text of message
* **_Attachment_** Attachment - attachment of message. Can be button, generic or receipt

text must be UTF-8 and has a 320 character limit
You cannot send a text and an attachment together, please read the Send API Reference for more details