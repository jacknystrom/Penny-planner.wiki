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
Request:


# Authentication: 
Description of any authentication mechanisms used (e.g. API keys and how they are managed).
Plaid requires a Client Id and a secret for every call to one of it's endpoints. These codes are stored in the environment variables for each individual cloud function in google cloud run. 