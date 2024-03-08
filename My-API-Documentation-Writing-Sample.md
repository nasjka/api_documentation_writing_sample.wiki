This is the technical writing portfolie of Anastasija Kulikova

#Sample Stripe API Documentation
## Introduction
 -> what is Stripe; what's this API all about; use this API for... finance management of online stores
## How to connect to the Stripe API
 ... To connect to Stripe API, you need to use the https://api.stripe.com base URL
You also need to register for an account on stripe.com, to be able to get full access.

## How to authenticate to the Stripe API
go there... do that... obtain the API key
Stripe API supports the following types of authentification:
- bearer token:
give them example how it looks like

## Requests and Responses of the Stripe API
what at the requests you can use...
what can you expect as a response

## Functionality:
What can one do using the Stripe API?

as a developer using the Stripe API you can
- check balance on a credit card

### Balance
You can use the Balance Request to find out what's the amount available on a credit card

`GET` operation is possible only for this request
End-point for this operation: 

`{{baseURL}}/v1/balance`
#### Responses

Responses will return standart codes.

Response Code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

#### Parameters:

`parameter1` - this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example...





