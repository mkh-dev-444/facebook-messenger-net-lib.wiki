# WelcomeMessage

represents welcome message which can be set to bot page at Facebook

## Fields

* **_string_** SettingType - system field always must be set to "call_to_actions"
* **_string_** ThreadState - system field always must be set to "new_thread"
* **_IList<WelcomeMessageCallToAction>_** CallToActions - list of structured info to send in Welcome Message by bot

## WelcomeMessageCallToAction

### Fields

* **_string_** Payload - payload which will send to user by bot in welcome message