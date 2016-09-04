# ReceiptTemplate 

represent a receipt template type payload of attachment

## Fields

* **_string_** RecipientName - name of receipt
* **_string_** OrderNumber - number of order
* **_string_** Currency - currency of order
* **_string_** PaymentMethod - payment method for receipt
* **_string_** Timestamp - time of order
* **_string_** OrderUrl - url of order at site etc.
* **_IList<ReceiptTemplateElement>_** Elements - list of ReceiptTemplateElement type objects which will be send to user in bot message to choose goods etc.
* **_ReceiptTemplateSummary_** Summary - ReceiptTemplateSummary object for receipt summary. Represents total taxes, total price etc.
* **_Address_** Address - address of oreder (shipping etc.)
* **_IList<ReceiptAdjustments>_** Adjustments  - list of ReceiptAdjustments type objects which represents name and amount of goods

* order_number must be unique for each user
* payment_method is required but is a String. You may insert an arbitrary string here but we recommend providing enough * * information for the person to decipher which payment method and account they used (e.g., the name of the payment method and partial account number)
* elements has a maximum of 100
* elements sort order is not guaranteed
* address is optional. If you do not ship an item, you may omit these fields
* adjustments allow a way to insert adjusted pricing (e.g., sales). Adjustments are optional


