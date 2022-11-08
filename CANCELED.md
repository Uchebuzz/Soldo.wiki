# Canceled 
A Payment Intent object could be canceled when it is in one of these statuses: require payment method, requires capture, requires confirmation, requires action, or processing.
Once canceled, no additional charges will be made by the Payment Intent and any operations on the Payment Intent will fail with an error. For Payment Intents with status=’requires capture’, the remaining amount capturable will automatically be refunded.
No additional charges will be made by the payment intent

## Reasons for cancellation
* Requested by customer. 
* Suspicions of fraudulent activities
* Abandoned transaction 
* Possible values are duplicate.
