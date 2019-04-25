# Public API reference
## Content
* Purchases
    - [Get products list](#get-products-list)
    - Purchase an item with ID
    - [Purchase an item with SkProduct](#purchase-item)
    - Restore purchases
    - Download content bound to purchase
* Verification
    - Get local receipt
    - Get remote receipt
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
    case .succeeded(let purchase):
        self.unlockContent(for: purchase)
        break
    case .failed(let error):
        print(error.localizedDescription)
    }
})
```
          