# Public API reference
## Content
* Purchases
    - Purchase an item with ID
    - Obtain owned purchases
    - Consume owned purchases

###  How to use

* To setup billing and launch billing flow you must implement `BillingListener` and define all callbacks
* You must call `GoogleBillingHelper.init(context, billingListener)` and pass your `BillingListener` implementation and Context before other SDK calls
* To launch purchase flow you must use `GoogleBillingHelper.purchase(activity, purchaseItem)`. 'PurchaseItem' is a class that contains all necessary information about purchases and SKU. For this method it's important to set valid SKU id as `purchaseId` in `PurchaseItem` and pass `Activity` reference
* `GoogleBillingHelper.loadPurchses()` will call `onPurchaseLoaded(purchases)` in your implemented `BillingListener` and provide list of the owned purchases as `List<PurchaseItem>`. It's important to keep in mind that **this method will not return _consumed_ items!**
* To _consume_ one of your owned purchases you must call `GoogleBillingHelper.consume(purchaseItem)` and pass valid `PurchaseItem`

You can find more info how to set up your SKU items in Google Console here:
https://developer.android.com/google/play/billing/billing_overview