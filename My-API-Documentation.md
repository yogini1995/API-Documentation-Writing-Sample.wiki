This is the Technical Writing Portfolio of Yoginee Mandke.

# Sample Stripe API Documentation

## Introduction
*  What is Stripe API; The Stripe API is organized around REST. Our API has predictable resource-oriented URLs, accepts form-encoded request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs; This API is used for Financial Services

## How to connect to Stripe API
* To connect to Stripe API, you need to use the https://api.stripe.com base URL.
* You also need to register for an account to Stripe.com, to get full access.

## How to authenticate to Stripe API
* Go to your Stripe Account
* Search for Stripedev
* Click on Developers API
* You will get Secret Key there
* Stripe API supports Bearer Token type of authentication

* As an Example: Token Type: Bearer and Secret key - sk_test_51RAk7BBTpRy7TbzehHf71V5C1BYWCitbc5pnb9wXWM1F1vALp1J8bEmkUt6WNycvNDBhpZTL1GnyPDAvWa7uaIiE00bc3EhxRf

## Request And Responses of Stripe API
`200` OK
`400` Bad Response

## Functionality

As a developer using Stripe API you can:
* Check balance of a credit card
* You can use the balance request to check available amount in credit card.
* You can perform `GET` operation.
* End point for this operation: `{{baseUrl}}/v1/balance`

## Responses
-> In response you will get code as below
-> Response Code `200: Ok`
-> Code returned is:
`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`










