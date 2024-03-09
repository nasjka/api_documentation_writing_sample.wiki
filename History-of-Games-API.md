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

An example of how bearer token looks like: `sk_test_544s1eqFs0PYSzvDAe6NSpd5TAbRjjxtrv43ldgZJUStnW1040ErLTKq`

## Errors

The History of Games API uses conventional HTTP response codes to indicate the success or failure of an API request. In general: Codes in the 2xx range indicate success. Codes in the 4xx range indicate an error that failed given the information provided (e.g., a required parameter was omitted, a charge failed, etc.). Codes in the 5xx range indicate an error with History of Games’s servers.

<div class="⚙ r2 a2k a9p a9q a4c ad a6l a6m a2h ak as a6n a3a a9r a9s a9t a9u a6k ⚙1urxqj7" style="box-sizing: border-box; overflow-wrap: break-word; margin: 0px; padding: var(--s-padding-top) var(--s-padding-right) var(--s-padding-bottom) var(--s-padding-left); border-width: 0px 0px 1px; border-style: solid; border-color: var(--kw3xzv); border-image: initial; flex: var(--s-flex-y); --s-align-self-x: flex-start; align-self: var(--s-align-self-x); --s-baseline-multiplier: 0; --s-flex-x: 1 1 auto; --s-align-self-y: center; --s-flex-y: 0 1 auto; font-weight: var(--s-1xg373l); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; text-transform: uppercase; --s-line-height: var(--upk52l); line-height: var(--upk52l); --s-font-size: var(--s-7ioz4p); font-size: var(--s-7ioz4p); --s-ascender: calc(var(--s-9x526r) / var(--jvoyy3)); --s-cap-height: calc(var(--yihrhi) / var(--jvoyy3)); --s-x-height: calc(var(--s-1os7hmt) / var(--jvoyy3)); --s-descender: calc(var(--jf3g7u) / var(--jvoyy3)); --s-row-gap: 0px; --s-column-gap: 0px; --s-padding-top-ref: 0px; --s-padding-right-ref: 0px; --s-padding-bottom-ref: 0px; --s-padding-left-ref: 0px; width: var(--s-1i08890); background-color: var(--s-1b353s6); --s-padding-top: var(--r8wto7); --s-padding-left: var(--s-1qk870n); --s-padding-right: var(--s-1qk870n); --s-padding-bottom: var(--r8wto7); border-top-left-radius: var(--s-1jp3non); border-bottom-right-radius: 0px; border-bottom-left-radius: 0px; border-top-right-radius: var(--s-1jp3non); color: rgb(53, 58, 68); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">HTTP STATUS CODE SUMMARY</div><div class="⚙  a9v a9w a2k ⚙1oh59h0" style="box-sizing: border-box; overflow-wrap: break-word; margin: 0px; padding: 12px; border: 0px; flex: var(--s-flex-y); --s-align-self-x: flex-start; align-self: var(--s-align-self-x); --s-baseline-multiplier: 0; --s-flex-x: 1 1 auto; --s-align-self-y: center; --s-flex-y: 0 1 auto; --s-padding-top: 12px; --s-padding-right: 12px; --s-padding-bottom: 12px; --s-padding-left: 12px; --s-row-gap: 0px; --s-column-gap: 0px; --s-padding-top-ref: 0px; --s-padding-right-ref: 0px; --s-padding-bottom-ref: 0px; --s-padding-left-ref: 0px; width: var(--s-1i08890); overflow-x: auto; color: rgb(53, 58, 68); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
200 | OK | Everything worked as expected.
-- | -- | --
400 | Bad Request | The request was unacceptable, often due to missing a required parameter.
401 | Unauthorized | No valid API key provided.
402 | Request Failed | The parameters were valid but the request failed.
403 | Forbidden | The API key doesn’t have permissions to perform the request.
404 | Not Found | The requested resource doesn’t exist.
409 | Conflict | The request conflicts with another request (perhaps due to using the same idempotent key).
429 | Too Many Requests | Too many requests hit the API too quickly. We recommend an exponential backoff of your requests.
500, 502, 503, 504 | Server Errors | Something went wrong on Stripe’s end. (These are rare.)

</div>



