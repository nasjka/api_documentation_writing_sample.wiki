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
variable: `secret_key: sk_test_544s1eqFs0PYSzvDAe6NSpd5TAbRjjxtrv43ldgZJUStnW1040ErLTKq`

## Errors

The History of Games API uses conventional HTTP response codes to indicate the success or failure of an API request. In general: Codes in the 2xx range indicate success. Codes in the 4xx range indicate an error that failed given the information provided (e.g., a required parameter was comitted, a charge failed, etc.). Codes in the 5xx range indicate an error with History of Games’s servers.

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
It is mandatory header's attribute
Specify the day which you want to retreive the history of games

Example: `2024-02-28T00:00:00Z`

Example of query:
`curl --location 'https://api.hog.com/v1/casino_history/1254' \
--header 'livemode: true' \
--header 'date: 2024-02-28T00:00:00Z'`

#### Parameters:
There are not mandatory parameters if you want to retrieve all data for specific casino

Optional parameters:

`table` : type Integer

Filter out table by it is ID

`dealer`: type String

Filter out dealer by Full Name

`player` : type String

Filter out player by it is Full Name

`bets` : type Numeric

Filter out bets by an amount

Example of query:
`curl --location 'https://api.hog.com/v1/casino_history/1254?dealer=John%20Smith' \`
`--header 'livemode: true' \`
`--header 'date: 2024-02-28T00:00:00Z'`

#### Returns

Returns a history of games for the casino that is requested by it is ID and specific date.
Response has JSON format.
Responses will return standart codes.

`Response Code 200: OK`

`{
  "Casino": {
    "id": "12345",
    "object": "casino",
    "date": "2024-02-28T00:00:00Z",
    "total_games": "1",
    "total_bets_amount": "450",
    "games": [
      {
        "gameCode": "416",
        "gameName": "Wheel",
        "status": "played",
        "tables": [
          {
            "table": "23",
            "players": [
              {
                "player1": {
                  "player": "John Smith",
                  "playerID": "2345",
                  "name": "John",
                  "surname": "Smith",
                  "sex": "male",
                  "age": "33",
                  "country": "UK",
                  "bets": [
                    {
                      "amount": "450"
                    }
                  ],
                  "dealers": [
                    {
                      "dealer": "Lisa White",
                      "dealerID": "345",
                      "name": "Lisa",
                      "surname": "White",
                      "sex": "female",
                      "age": "45"
                    }
                  ]
                }
              }
            ]
          }
        ]
      }
    ]
  }
}`









