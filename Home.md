__TOC__

= Project Overview =
== Purpose ==
RobustMail is a mail delivery service, that allows abstraction between multiple mail delivery providers and improves the reliability of message delivery by employing a failover mechanism in case some of the underlying services is unavailable.
== Restrictions and Assumptions ==
<ul>
<li>
Messages will be sent by the instance owner or its trusted associates to conduct their relevant cammunication.
Identification of spamming behavior is out of service scope.
</li>
<li>
Message delivery is important - successful delivery is favored over latency, losing 200 ms or more of queued messages does not fulfill the acceptance criteria. 
</li>
<li>
 Non-repudiation is out of scope  - the service makes best effort to suggest recipient address correction and deliver the message to the proper mail provider and assumes that it will handle it properly, not when or whether the recipients have opened it.
</li>
</ul>


= Architecture =
== Overview ==
The service is accessible through an API or simple Front-end.
Upon receiving a message it enters the Celery task queue and is then passed to the MessageService, which takes care of choosing the most preferred working provider, which to process the message.
== Message Broker ==
Celery is listed as a non-functional requirement for assynchronous processing. Celery supports multiple message brokers, but the best supported,widely used and recommended by Celery are:
===Redis===
Redis is a high performance message broker and supports most of the features. However as per its oficial persistence documentation [http://redis.io/topics/persistence] it favors low latency over keeping the latest written data in case of service failure and the recommended mode to improve that is AOF with fsync every second. They also list potential issues with the append only mode. 
===RabbitMQ===
RabbitMQ is the recommended solution, it is widely deployed, tested and supports all features, including delivery acknowledgements. Focuses on reliability, however allows multiple configurations to improve performance. It also includes management and monitoring solutions. 
== Provider Priority ==
A modern mail delivery provider has relatively low server failure rates, so it is assumed that the service owner has a preferred mail provider with high message sending quota and keeps the additional services with lower quotas for failover.
The provider priority algorithm tries to send the message with the top preferred provider that is assumed available. In case that fails, the provider is retried after a fixed time, preference considered. In case all providers are unavailable,
waiting time until the next retry is applied. This simple approach allows a good balance between time to return to the primary service and requests count in case of service failure. 
== Deployment, etc. ==
Completing this step quickly being a priority, Heroku was chosen as a Cloud platform and Travis CI as a continuous integration tool. They have free versions and integrate pretty seamlessly with Github and with each other, while keeping the boilerplate code to a minimum. Heroku supports all of the products required for the development natively
= Future releases =
=== Front end ===
Support for complex messages, rich text editor, etc.
=== Security ===
Add HTTPS for the application, login for senders in the front end, api keys for the REST API
