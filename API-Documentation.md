![Logo](https://github.com/user-attachments/assets/0b35fef3-203b-4704-b92d-0c69bae3eadf)

# Purpose: 
The BrokeLess app uses the plaid api for authenticating with the users bank account and  collecting information from it. Due to monetary and security reasons our implementation uses a sandbox account, which automatically connects every user to a fake account set up with fake transactions. 
# API Endpoints: 
List of API endpoints with descriptions of their purpose.
* https://sandbox.plaid.com/link/token/create : This endpoint creates a Link token, which allows access to plaid authentication. On creation of the token several configurations are passed in which determine things like which plaid products will be accessible after authentication is complete or which language the authentication screens will display. The token is created in a firebase cloud function and passed back to the app with a flutterflow api call.
* https://sandbox.plaid.com/item/public_token/exchange : Upon completion of the authentication process a public token is created. This token can then be passed to plaid to acquire an access token. This endpoint is accessed via a cloud function which is called by a flutterflow api call.
*https://sandbox.plaid.com/transactions/sync : This endpoint returns a wealth of information about the users bank account  such as a complete list of transactions going back several months, several different types of information about those transactions(categories, payment type, ect.), and account balances. Optionally a "cursor" can be passed in which will only return new transactions from when the cursor was created.
* https://sandbox.plaid.com/transactions/recurring/get : extremely similar to the previous endpoint, except it only returns recurring transactions,. 

# Request and Response Formats: 
Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema.
* https://sandbox.plaid.com/item/public_token/exchange
Almost every request is in the form
{
 Secret:"secret"
 client_id:"client_id"

}
expceptions include create link token which is
{
 Secret:"secret"
 client_id:"client_id"
 products:["products"]
 lanugage:"language"

}
Create link token and token exchange only return a single string

The json schema for transactions shall be listed at the bottom of the page due to it's size



# Authentication: 
Description of any authentication mechanisms used (e.g. API keys and how they are managed).
Plaid requires a Client Id and a secret for every call to one of it's endpoints. These codes are stored in the environment variables for each individual cloud function in google cloud run. 


Transactions schema:
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "accounts": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "account_id": { "type": "string" },
          "balances": {
            "type": "object",
            "properties": {
              "available": { "type": "number" },
              "current": { "type": "number" },
              "iso_currency_code": { "type": "string" },
              "limit": { "type": ["number", "null"] },
              "unofficial_currency_code": { "type": ["string", "null"] }
            },
            "required": ["available", "current", "iso_currency_code", "limit", "unofficial_currency_code"]
          },
          "mask": { "type": "string" },
          "name": { "type": "string" },
          "official_name": { "type": "string" },
          "subtype": { "type": "string" },
          "type": { "type": "string" }
        },
        "required": ["account_id", "balances", "mask", "name", "official_name", "subtype", "type"]
      }
    },
    "added": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "account_id": { "type": "string" },
          "account_owner": { "type": ["string", "null"] },
          "amount": { "type": "number" },
          "iso_currency_code": { "type": "string" },
          "unofficial_currency_code": { "type": ["string", "null"] },
          "category": {
            "type": "array",
            "items": { "type": "string" }
          },
          "category_id": { "type": "string" },
          "check_number": { "type": ["string", "null"] },
          "counterparties": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "name": { "type": "string" },
                "type": { "type": "string" },
                "logo_url": { "type": "string" },
                "website": { "type": "string" },
                "entity_id": { "type": "string" },
                "confidence_level": { "type": "string" }
              },
              "required": ["name", "type", "logo_url", "website", "entity_id", "confidence_level"]
            }
          },
          "date": { "type": "string", "format": "date" },
          "datetime": { "type": "string", "format": "date-time" },
          "authorized_date": { "type": "string", "format": "date" },
          "authorized_datetime": { "type": "string", "format": "date-time" },
          "location": {
            "type": "object",
            "properties": {
              "address": { "type": ["string", "null"] },
              "city": { "type": ["string", "null"] },
              "region": { "type": ["string", "null"] },
              "postal_code": { "type": ["string", "null"] },
              "country": { "type": ["string", "null"] },
              "lat": { "type": ["number", "null"] },
              "lon": { "type": ["number", "null"] },
              "store_number": { "type": ["string", "null"] }
            },
            "required": ["address", "city", "region", "postal_code", "country", "lat", "lon", "store_number"]
          },
          "name": { "type": "string" },
          "merchant_name": { "type": "string" },
          "merchant_entity_id": { "type": "string" },
          "logo_url": { "type": "string" },
          "website": { "type": "string" },
          "payment_meta": {
            "type": "object",
            "properties": {
              "by_order_of": { "type": ["string", "null"] },
              "payee": { "type": ["string", "null"] },
              "payer": { "type": ["string", "null"] },
              "payment_method": { "type": ["string", "null"] },
              "payment_processor": { "type": ["string", "null"] },
              "ppd_id": { "type": ["string", "null"] },
              "reason": { "type": ["string", "null"] },
              "reference_number": { "type": ["string", "null"] }
            },
            "required": ["by_order_of", "payee", "payer", "payment_method", "payment_processor", "ppd_id", "reason", "reference_number"]
          },
          "payment_channel": { "type": "string" },
          "pending": { "type": "boolean" },
          "pending_transaction_id": { "type": ["string", "null"] },
          "personal_finance_category": {
            "type": "object",
            "properties": {
              "primary": { "type": "string" },
              "detailed": { "type": "string" },
              "confidence_level": { "type": "string" }
            },
            "required": ["primary", "detailed", "confidence_level"]
          },
          "personal_finance_category_icon_url": { "type": "string" },
          "transaction_id": { "type": "string" },
          "transaction_code": { "type": ["string", "null"] },
          "transaction_type": { "type": "string" }
        },
        "required": ["account_id", "amount", "iso_currency_code", "category", "category_id", "date", "datetime", "location", "name", "merchant_name", "transaction_id"]
      }
    },
    "modified": {
      "type": "array",
      "items": {
        "$ref": "#/properties/added/items"
      }
    },
    "removed": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "account_id": { "type": "string" },
          "transaction_id": { "type": "string" }
        },
        "required": ["account_id", "transaction_id"]
      }
    },
    "next_cursor": { "type": "string" },
    "has_more": { "type": "boolean" },
    "request_id": { "type": "string" },
    "transactions_update_status": { "type": "string" }
  },
  "required": ["accounts", "added", "modified", "removed", "next_cursor", "has_more", "request_id", "transactions_update_status"]
}
