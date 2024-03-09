# History of Games API Documentation
## Introduction
 The History of Games API is the Internal WEB API organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). This API has predictable resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes and authentication.

The use of this API is to retrieve history of games played during the day at a specific casino.
API provides basic information about:
* played games
* tables
* dealers
* players
* bets

The History of Games API doesn’t support bulk updates. You can work on only one object per request.

## How to connect to the History of Games API
To connect to History of Games API, you need to use the https://api.hog.com base URL.
You also need to register for an account on mycasino.com, to be able to get full access.

## How to authenticate to the History of Games API

The History of Games API uses API keys to authenticate requests. The secret ID can be found logging in into your account. You should choose Bearer Token type of Authorization every time when send request to the API.

Test mode secret keys have the prefix skey_test_ and live mode secret keys have the prefix skey_live_

An example of how bearer token looks like: `{{secret_key}}`
variable: secret_key: `sk_test_544s1eqFs0PYSzvDAe6NSpd5TAbRjjxtrv43ldgZJUStnW1040ErLTKq`

## Errors

The History of Games API uses conventional HTTP response codes to indicate the success or failure of an API request. In general: Codes in the 2xx range indicate success. Codes in the 4xx range indicate an error that failed given the information provided (e.g., a required parameter was omitted, a charge failed, etc.). Codes in the 5xx range indicate an error with History of Games’s servers.

## Requests and Responses of the History of Games API:

### Casino Object:

#### Method `GET`

#### Endpoint: 
`GET v1/casino_history/`
This is an object representing your Casino information (. To retrieve information about history of games you should specify Casino ID as a URL parameter.
Example: `https://api.hog.com/v1/casino_history/1254`

#### Headers's Attributes:
`livemode`: type boolean
Has the value `true` if the object exists in live mode or the value `false` if the object exists in test mode.

`date` : type date
Specify the day which you want to retreive the history of games
Example: `2024-02-28T00:00:00Z`

Example of query:
`curl --location 'https://api.hog.com/v1/casino_history/1254' \
--header 'livemode: true' \
--header 'date: 2024-02-28T00:00:00Z'`

#### Parameters:
There are not mandatory parameters if you want to retrieve all data for specific casino

Optional parameters:

`tables` : type Integer
Filter out table by it is ID

`dealers`: type String
Filter out dealer by Full Name

`players` : type String
Filter out player by it is Full Name

`bets` : type Numeric
Filter out bets by an amount

Example of query:
`curl --location 'https://api.hog.com/v1/casino_history/1254?dealers=John%20Smith' \`
`--header 'livemode: true' \`
`--header 'date: 2024-02-28T00:00:00Z'`








This request retrieve You can retrieve it to see the balance currently on your Stripe account.

You can also retrieve the balance history, which contains a list of [transactions](https://docs.stripe.com/reporting/balance-transaction-types) that contributed to the balance (charges, payouts, and so forth).

The available and pending amounts for each currency are broken down further by payment source types.
https://api.hog.com/v1/casino/1254






