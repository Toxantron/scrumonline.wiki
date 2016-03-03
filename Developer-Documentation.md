# REST API
Scrumonline offers a JSON REST API for developers of apps or to extend the project. The API is available at /api.php and requires two default query parameters - the controller and the method. So the standard query URL might look like this:
__/api.php?c=poll&m=list__

# Ticketing plugin
On the client side the app can be extended with plugins for ticketing systems. A ticketing plugin consists of two components:
1. JS model
2. HTML template

## JS model
The plugins JS model must be an object with some standard attributes and functions. It must be added to the source array of the scrum global. The following properties and methods are mandatory, the rest is up to you. You have access to your object within the template by binding to __current.<property>__ like in any other angular application. The same applies for modules. Once you fetched the topic from the ticketing system, you must call __scrum.pc.startPoll(topic)__.
````js
    scrum.sources.push({
      /* Standard members for each plugin */
      name: "Redmine",
      position: 2,     
      view: "templates/redmine_source.html",
      feedback: false,  // Flag that the plugin wants feedback when the poll was completed
      // Feedback call for completed poll
      completed: function(result) {
  	var value = result;
        this.feedback = true;
      }

      /* Plugin specific code */
      // Load issue from ticketing system
      loadIssue: function() {
        this.feedback = false;
        /* Some ticketing code */
  	scrum.$http.get(url).then(function(response) {
          var story = response.story;
  	  scrum.pc.startPoll(story.topic);
  	});
      },  
    });