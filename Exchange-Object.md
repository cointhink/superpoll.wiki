```json
{
  "name": "poloniex",
  "markets": { "url": "",
               "format": "(function(body){return [market]})"
             },
  "market_pairs": {"url": "",
                   "format": "(function(body) { return market_pairs })"},
  "orderbook":{"url": "",
               "format": "(function(exchange, market, bidsaks) { return offers })"}
}
```
markets function returns an array of `{base: "", quote: ""}`

market_pairs function returns the [[Common Orderbook Object]]

#### poloniex example
poloniex market_pairs (special case. one url returns all markets)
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

poloniex orderbook format (special case)
```javascript
(function(offer){
  return {price: offer[0], quantity: offer[1]}
})
```
