# Public API reference
## Content
* Purchases
    - [Get products list](#get-products-list)
    - [Purchase an item with SkProduct](#purchase-item)
    - [Restore purchases](#restore-purchases)
    - Download content bound to purchase
* Verification
    - [Get local receipt](#get-local-receipt)
    - [Refresh receipt](#refresh-receipt)
    - Verify receipt
    - Verify purchase
    - Verify subscription

## Usage

### Get products list

```swift
BillingHelper.sharedInstance.products(["com.applicaster.iap.purchase1"]) { (result) in
    for product in result.products {
        print("Product \(product.localizedTitle) is available")
    }
    
    if result.invalidIdentifiers.count > 0 {
        print("Invalid IDs: \(result.invalidIdentifiers)")
    }
    
    if let error = result.error {
        print(error.localizedDescription)
    }
}
```
### Purchase item 

```swift
BillingHelper.sharedInstance.purchase(product, amount: 1, finishing: true, completion: { (result) in
    switch result {
    case .success(let purchase):
        self.unlockContent(for: purchase)
        break
    case .failure(let error):
        print(error.localizedDescription)
    }
})
```

### Restore purchases

```swift
BillingHelper.sharedInstance.restore(finishing: true) { (result) in
    switch result {
    case .success(let transactions):
        let purchasedItemIDs = transactions.map({ $0.payment.productIdentifier })
    case .failure(let error):
        print(error.localizedDescription)
    }
}
```

### Get local receipt
Can return nil.
```swift
BillingHelper.sharedInstance.localReceiptData()
```

### Refresh receipt
```swift
BillingHelper.sharedInstance.refreshReceipt { (result) in
    switch result {
    case .success:
        break
    case .failure(let error):
        print(error.localizedDescription)
    }
}
```
          