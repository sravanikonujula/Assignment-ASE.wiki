## Name: Sravani Konujula
## Class ID: 46

## Given Task

Using Node.js Express Framework, complete the following tasks.

1. Create a Private REST service that is Mashup of at least two public REST services.

2. Use this private web service in your web/mobile/hybrid application

3. Try to use a different web service and create some good use case

4. Application should have good UI/UX.

### Rest Services Mashup Application

This REST Service mashup application is a mashup of two API'S they are as follows:

Google Knowledge Graph Search API:

The Knowledge Graph Search API lets you find entities in the Google Knowledge Graph.

Getting a ranked list of the most notable entities that match certain criteria.

Predictively completing entities in a search box.

Annotating/organizing content using the Knowledge Graph entities.

### TestRest js page

In the TestRest.js page, there is code implementation for both public REST services firstly there are three functions for each button i.e. what should happen when each button is triggered. So in the testrest page first there is an implementation for google knowledge graph API and how to get the extracted analysis data in a readable output then there is an implementation for Dandelion API to do semantic text analysis to place in what department the text is more likely to be in.

### Server js page

In the Server.js page, we create Server which is similar to Apache HTTP Server and make the server run, so that we can launch our application in this server. So, the server created will have HTTP Request and Returns and Request is made by a client through browser or console and then return the response accordingly.

### Client js page

In the Client.js page, we handle the responses in contrast with the server where it handles requests. So, the requests are passed to server and response is found in form of a URL, where URL pattern for home page is mentioned so that the response can be viewed by the user.
