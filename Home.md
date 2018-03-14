# API Overview
This is the private API for MealsMadeEasy. Both mobile apps use this backend which integrates with Firebase and other third parties to deliver all information throughout the app.

## Getting started
Currently, no API key is necessary to use this API, making it not-at-all private. This will change in the future to restrict access to certain authorized applications, so if all of your application calls are suddenly failing, you'll need to check back here to get your app approved. Sorry about that.

All API calls are standard REST calls, so GET, POST, PUT and other related verbs are your friends with this API. When you're ready to integrate an endpoint into the application, check out the documentation for that particular endpoint in that sidebar. There are also a few pages that will apply to several references (like authorization), so check those out too if they're relevant.

## Recent changes
 - **Jan 20, '18** – User profile endpoints are now available
 - **Feb 9, '18** – Suggested meal endpoint is now available
 - **Feb 23, '18** – Meal plan endpoints are now available
 - **March 14, '18** - Adds a (currently optional) API token header for all requests. This will become mandatory soon.