## Common Orderbook Format

### Orderebook
```json
{
  "exchange": "tradedango",
  "date": "iso8601",
  "currencies":  { "base": "btc", "quote": "eth"},
  "asks": [ {"quantity": "2.3",
                "price": "4.23" },
            {"quantity": "12.3",
                "price": "4.25" } ],
  "bids": [ {"quantity": "15.3",
                "price": "4.21" },
            {"quantity": "3.3",
                "price": "4.19" } ]
}
```
