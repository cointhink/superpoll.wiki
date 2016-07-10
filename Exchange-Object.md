```json
{
  "name": "poloniex",
  "market_pairs": {"url": "",
                   "format": "function(result) { return market_pairs }"},
  "orderbook":{"url": "",
               "format": "function(exchange, market, bidsaks) { return offers }"}
}
```

market_pairs function returns the [[Common Orderbook Object]]

poloniex market_pairs
```javascript
(function(body){
  return Object.keys(body).map(
          function(market){ 
               var bidsasks = body[market]; 
               pair = market.split("_"); 
              return { exchange: exchange.id, 
                       market: {base: pair[0], quote: pair[1]}, 
                       bids: bidsasks.bids, 
                       asks: bidsasks.asks
                      }
            })
})
```
