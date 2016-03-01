# REST API
Scrumonline offers a JSON REST API for developers of apps or to extend the project. The API is available at /api.php and requires two default query parameters - the controller and the method. So the standard query URL might look like this:
__/api.php?c=poll&m=list__

# Ticketing plugin
On the client side the app can be extended with plugins for ticketing systems. A ticketing plugin consists of two components:
1. JS model
2. HTML template

## JS model
The plugins JS model must be an object with some standard attributes and functions. It must be added to the source array of the scrum global.