# facebook-messenger-net-lib

[Official API docs](https://developers.facebook.com/docs/messenger-platform)

[Example of usage](https://github.com/HiznyakNikita/social-pools-blocks/tree/develop)

## API methods Description

### Messages methods

* [SendTextMessageAsync](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Method-SendTextMessageAsync) - sends a text message to to user
* [SendButtonTemplateMessageAsync](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Method-SendButtonTemplateMessageAsync) - sends a message with button template structure to user
* [SendGenericTemplateMessageAsync](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Method-SendGenericTemplateMessageAsync) - sends a message with generic template message to user
* [SendReceiptTemplateMessageAsync](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Method-SendReceiptTemplateMessageAsync) - sends a message with receipt template message to user

### Settings methods

* [SendWelcomeMessageAsync](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Method-SendWelcomeMessageAsync) - set welcome message for page
* [DeleteWelcomeMessageAsync](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Method-DeleteWelcomeMessageAsync) - delete welcome message from page
* [GetUserProfileDataAsync](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Method-GetUserProfileDataAsync) - gets user profile data
* [SubscibeAppToPageAsync](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Method-SubscibeAppToPageAsync) - subscribe page to app by access_token

## Types description

### General types

* [Message](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-Message) - represent a message which sends to user
* [Recipient](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-Recipient) - represents recipient of message
* [UserProfile](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-UserProfile) - represents user profile data which returned by MessengerAPI
* [WelcomeMessage](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-WelcomeMessage) - represents welcome message which can be set to bot page
* [ApiError](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-ApiError) - represents error which can be returned from MessengerAPI

### Attachment types

* [Attachment](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-Attachment) - represent a Image or Template attachment to message which sends to user
* [TemplatePayload](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-TemplatePayload) - represent a template type payload of attachment
* [ImagePayload](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-ImagePayload) - represent a image type payload of attachment
* [ButtonTemplate](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-ButtonTemplate) - represent a button template type payload of attachment
* [GenericTemplate](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-GenericPayload) - represent a generic template type payload of attachment
* [ReceiptTemplate](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-ReceiptPayload) - represent a receipt template type payload of attachment

### Parts of attachment types

* [MessageButton](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-MessageButton) - represent a button which will be send to user in button template attachment of message
* [GenericTemplateElement](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-GenericTemplateElement) - represent a element which will be send to user in generic template attachment of message
* [ReceiptTemplateElement](https://github.com/HiznyakNikita/facebook-messenger-net-lib/wiki/Type-ReceiptTemplateElement) - represent a element which will be send to user in receipt template attachment of message