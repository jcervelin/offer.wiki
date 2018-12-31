## Save offer

REQUEST
``` Javascript
{
  "currency": "GBP",
  "description": "Description of a product",
  "endOffer": "20/02/2019",
  "name": "Plate",
  "offerPrice": 3.0,
  "price": 5.0,
  "startOffer": "21/12/2018"
}
```
RESPONSE
``` Javascript
[
  {
    "id": "5c2a29a32be9aca0d0ee604e",
    "name": "Plate",
    "price": 5,
    "offerPrice": 3,
    "startOffer": "21/12/2018",
    "endOffer": "20/02/2019",
    "currency": "GBP",
    "description": "Description of a product"
  }
]
```

## Cancel offer
REQUEST
``` Javascript
PUT - http://localhost:8080/api/offers/5c2a29a32be9aca0d0ee604e
```
RESPONSE
``` Javascript
[
  {
    "id": "5c2a29a32be9aca0d0ee604e",
    "name": "Plate",
    "price": 5,
    "offerPrice": 3,
    "startOffer": "21/12/2018",
    "endOffer": "30/12/2018",
    "currency": "GBP",
    "description": "Description of a product"
  }
]
```