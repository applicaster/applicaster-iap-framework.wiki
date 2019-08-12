
# Public API reference

## Content
* Purchases
    - <a href="#set-up-billing-listener">Set up BillingListener</a>
    - <a href="#framework-initialization">Initialize BillingHelper</a>
    - <a href="#sku-details">Obtain SKU details by product ID</a>
    - <a href="#purchase-item">Purchase an item with obtained SKU details</a>
    - <a href="#obtain-purchases">Obtain owned purchases</a>
    - <a href="#consume-purchases">Consume owned purchases</a>

* Verification
    - <a href="#validate-purchases">Validate purchases locally</a>


<a name="set-up-billing-listener" />

### Set up BillingListener
To setup billing and launch billing flow you must implement `BillingListener` and define all callbacks.
```kotlin
class BillingExample : BillingListener {
    
    override fun onPurchaseConsumed(purchaseToken: String) {
        // your code here
    }

    override fun onPurchaseConsumptionFailed(statusCode: Int, description: String) {
        // your code here
    }

    override fun onPurchaseLoaded(purchases: List<Purchase>) {
        // your code here
    }

    override fun onPurchaseLoadingFailed(statusCode: Int, description: String) {
        // your code here
    }

    override fun onSkuDetailsLoaded(skuDetails: List<SkuDetails>) {
        // your code here
    }

    override fun onSkuDetailsLoadingFailed(statusCode: Int, description: String) {
        // your code here
    }
    override fun onBillingClientError(statusCode: Int, description: String) {
       // your code here
    }
}
```

<a name="framework-initialization" />

### Initialize BillingHelper
You must call initialization function and pass your `BillingListener`implementation and application `Context` before other SDK calls.
```kotlin
GoogleBillingHelper.init(applicationContext, billingListener)
```
If initialization of the Billing client was failed you'll receive error code and description in `onBillingClientError` callback.

<a name="sku-details" />

### Obtain SKU details by product ID
Before starting purchase flow you must load a list of available `SkuDetails`. For do that just pass to `loadSkuDetails` function [`SkuType`](https://developer.android.com/reference/com/android/billingclient/api/BillingClient.SkuType.html) and list of items of this type. If `SkuDetails` will be loaded without any errors `onSkuDetailsLoaded(skuDetails)` function will be calleed in your implemented `BillingListener` and provide list of obtained `SkuDetails`. If any error occured - `onSkuDetailsLoadingFailed(statusCode, description)` will be called and provide status code of an error and detailed description of the error. [`SkuDetails`](https://developer.android.com/reference/com/android/billingclient/api/SkuDetails) is a class that represents an in-app product's or subscription's listing details.
You can call `loadSkuDetailsForAllTypes` function to obtain purchases for INAPP and SUBS types together and receive result in onSkuDetailsLoaded(skuDetails) function.

SKU details loading example:
```kotlin
// load SkuDetails list with 'in-app' SKU type
GoogleBillingHelper.loadSkuDetails(BillingClient.SkuType.INAPP, inAppSkuDetailsList)
// load SkuDetails list with 'subscribtion' SKU type
GoogleBillingHelper.loadSkuDetails(BillingClient.SkuType.SUBS, subsSkuDetailsList)
// load SkuDetails for INAPP and SUBS types by one call
// the first parameter of skus is sku and the second is SkuType of this sku
GoogleBillingHelper.loadSkuDetailsForAllTypes(skus: Map<String, String>)
``` 
`BillingListener` functions for handling result of `loadSkuDetails` function call:
```kotlin
override fun onSkuDetailsLoaded(skuDetails: List<SkuDetails>) {
    // your code here
}

override fun onSkuDetailsLoadingFailed(statusCode: Int, description: String) {
    // your code here
}
```

<a name="purchase-item" />

### Purchase an item with obtained SKU details
To launch purchase flow you must use `GoogleBillingHelper.purchase(activity, skuDetails)`. For this method it's important to set valid `SkuDetails` and pass `Activity` reference.
After calling this function you will be able to get list of [`Purchase`](https://developer.android.com/reference/com/android/billingclient/api/Purchase) items in `onPurchaseLoaded(purchases: List<Purchase>)` function or if something went wrong - `onPurchaseLoadingFailed(statusCode: Int, description: String)` will be called in your implemented `BillingListener`. `Purchase` is a class that represents an in-app billing purchase.

Start purchase flow example:
```kotlin
...
// start a purchase flow for item
GoogleBillingHelper.purchase(activity, skuDetails)
...
// handle a purchase flow result
override fun onPurchaseLoaded(purchases: List<Purchase>) {
    // your code here
}

override fun onPurchaseLoadingFailed(statusCode: Int, description: String) {
    // your code here
}
```

<a name="obtain-purchases" />

### Obtain owned purchases
`GoogleBillingHelper.restorePurchases(skuType)` will call `onPurchasesRestored(purchases)` in your implemented `BillingListener` and provide list of the owned purchases as `List<Purchase>`. If you want to restore purchases for both SkuType together you can call `restorePurchasesForAllTypes()` function and receive owned purchases for both types. It's important to keep in mind that **this method will not return _consumed_ items!**

Load purchases example:
```kotlin
...
GoogleBillingHelper.restorePurchases(skuType)
// or load owned purchases for both SkuTypes by one call
GoogleBillingHelper.restorePurchasesForAllTypes()
...
// hadle result
override fun onPurchasesRestored(purchases: List<Purchase>) {
    // your code here
}
```

<a name="consume-purchases" />

### Consume owned purchases
To _consume_ one of your owned purchases you must call `GoogleBillingHelper.consume(purchaseItem)` and pass valid `Purchase`. After calling this function you will be able to get purchases token in ` onPurchaseConsumed(purchaseToken: String)` function or if something went wrong - `onPurchaseConsumptionFailed(statusCode: Int, description: String)` will be called in your implemented `BillingListener`.

Consume purchase code example:
```kotlin
...
// call consume function
 GoogleBillingHelper.consume(purchase)
...
override fun onPurchaseConsumed(purchaseToken: String) {
    // your code here
}

override fun onPurchaseConsumptionFailed(statusCode: Int, description: String) {
    // your code here 
}
```

<a name="validate-purchases" />

### Validate purchases locally
To validate purchase on your device you can call `validatePurchases(appPublicKey, purchases)` function. Applicatin public key is a public key associated with the developer account. After calling this function you will be able to get list of valid `Purchase` items in `onPurchaseLoaded(purchases: List<Purchase>)`. If all of purchases items are invalid you'll receive an empty list. It's important to keep in mind that **it's strongly recommended to perform such check on your backend to prevent replacing this method with "constant true" if hackers decompile/rebuild your app.**

```kotlin
...
GoogleBillingHelper.validatePurchases(appPublicKey, purchases)
...
//handle result with list of valid purchases
override fun onPurchaseLoaded(purchases: List<Purchase>) {
    // your code here
}
```

You can find more info how to set up your SKU items in Google Console here:
https://developer.android.com/google/play/billing/billing_overview