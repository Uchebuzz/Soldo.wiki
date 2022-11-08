# Create
When creating a Payment Intent, it is advisable that as soon as the customer begins the checkout process and the amount is now known to you, you create a payment intent, to help track your sales funnel. 
If the amount changes, you can update its amount.

For instance, if the customer exits the checkout process and adds new items to their cart in order to purchase more items, the new amount should be updates.
In another case where the check, out process is interrupted by a lag in the network, it is also recommended you use the same payment Intent rather than creating a new one, as you know that every payment intent has a unique ID that you can use to retrieve it whenever you need it.
if you need it again. In the data model of this application, you can store the ID of the Payment Intent on the customer’s shopping cart or session to facilitate retrieval. The benefit of reusing the Payment Intent is that the object helps track any failed payment attempts for a given cart or session.

