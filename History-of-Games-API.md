# History of Games API Documentation
## Introduction
 The History of Games API is the INTERNAL WEB API organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). This API has predictable resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes and authentication.

The use of this API is to retrieve history of games played during the day at a specific casino.
API provides basic information about:
* played games
* tables
* dealers
* players
* bets

The History of Games API doesn’t support bulk updates. You can work on only one object per request.

## How to connect to the History of Games API
To connect to History of Games API, you need to use the https://api.hog.com base URL
You also need to register for an account on mycasino.com, to be able to get full access.
