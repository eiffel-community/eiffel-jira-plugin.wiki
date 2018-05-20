### What does it do?
***
The Eiffel JIRA Plugin is a proof-of-concept implementation that plays the role of an [event publisher](https://eiffel-community.github.io/eiffel-sepia/event-publishing.html), integrating [JIRA](https://www.atlassian.com/software/jira) into the [Eiffel protocol](https://github.com/Ericsson/eiffel).

### How does it work?
***
The Eiffel JIRA Plugin uses [Spring Boot](https://github.com/spring-projects/spring-boot) to spin up a webserver listening for [issue](https://developer.atlassian.com/cloud/jira/platform/rest/#api/2/issue-getIssue) related events from the JIRA [Webhook API](https://developer.atlassian.com/server/jira/platform/webhooks/). It then maps those events onto the Eiffel [vocabulary](https://github.com/Ericsson/eiffel/tree/master/eiffel-vocabulary) and emits the Eiffel events [directly](https://eiffel-community.github.io/eiffel-sepia/direct-publishing.html) to a RabbitMQ topic with routing keys conforming to the guidelines used by [Eiffel RemRem](http://ericsson.github.io/eiffel-remrem-semantics/routingAndBindingKeyConcepts.html).