## Common Orderbook Format

### Orderebook
```
{
  "exchange": "tradedango",
  "date": "iso8601",
  "currencies":  { "base": "btc", "quote": "eth"},
  "asks": [offer, offer]
  "bids": [offer, offer]
}
```

### Offer
```
{
  quantity: "2.3",
  price: "4.23"
}
```

