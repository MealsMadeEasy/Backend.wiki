# API Overview
This is the private API for MealsMadeEasy. Both mobile apps use this backend which integrates with Firebase and other third parties to deliver all information throughout the app.

## Getting started
All API calls are standard REST calls, so GET, POST, PUT and other related verbs are your friends with this API. When you're ready to integrate an endpoint into the application, check out the documentation for that particular endpoint in that sidebar. There are also a few pages that will apply to several references (like authorization), so check those out too if they're relevant.

## API Keys
Currently, no API key is necessary to use this API, making it not-at-all private. This will change **very soon**, so follow the steps here to make sure your app continues working.

There are two fields you need to send on **every** API request: `ApplicationID` and `ApiKey`. These are unique per application and can be found by asking someone politely. These fields should be sent as HTTP headers. If you push either value into a public repo, you will be shamed in Slack.

The server currently does not enforce these values, so for right now these values are ignored. To test your implementation, add an additional HTTP header called `ForceUsingTheNewApiValidationCheckToTestMyCode` with the value `true`. Don't push code that sends this flag into a public repo. If you push this flag into a public repo, you will be shamed in Slack. With this header present, you can then try adding the `ApplicationId` and `ApiKey` headers to your requests. Once you've got it working, take out the absurdly long flag and push your code. When the switch is made, the server will continue to fulfill your requests seamlessly.

If your application does not specify either an `ApplicationID` or `ApiKey`, the server will return a `400 BAD REQUEST` response. If either the `ApplicationID` or `ApiKey` are invalid, the server will return a `401 UNAUTHORIZED` response.

## Recent changes
 - **Jan 20, '18** – User profile endpoints are now available
 - **Feb 9, '18** – Suggested meal endpoint is now available
 - **Feb 23, '18** – Meal plan endpoints are now available
 - **March 14, '18** – Adds a (currently optional) API token header for all requests. This will become mandatory soon.
 - **March 16, '18** – Recipe endpoint is now available
 - **March 28, 2018** – Search endpoint is now available