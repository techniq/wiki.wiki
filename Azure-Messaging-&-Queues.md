## Comparison
- [What messaging queue should I use in Azure?](https://www.todaysoftmag.com/article/1260/what-messaging-queue-should-i-use-in-azure)
- [Comparison of Azure IoT Hub and Azure Event Hubs](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-compare-event-hubs)
- [Storage queues and Service Bus queues - compared and contrasted](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-azure-and-service-bus-queues-compared-contrasted)
- [Looking for clarity on Event Hubs vs Topics in Azure Service Bus](https://stackoverflow.com/questions/28183020/looking-for-clarity-on-event-hubs-vs-topics-in-azure-service-bus)
- [Azure Event Hubs vs Azure Messaging](http://microsoftintegration.guru/2015/03/03/azure-event-hubs-vs-azure-messaging/)
- [Events, Data Points, and Messages - Choosing the right Azure messaging service for your data](https://azure.microsoft.com/en-us/blog/events-data-points-and-messages-choosing-the-right-azure-messaging-service-for-your-data/)
- [Azure Functions: Choosing between queues and event hubs](https://hackernoon.com/azure-functions-choosing-between-queues-and-event-hubs-dac4157eee1c)

## [Azure Storage Queues](https://azure.microsoft.com/en-us/services/storage/queues/)
- Can store a large amount of data in queues (200TB), but must be consumed within 7 days
- Messages can only be consumed by a single consumer (competing for messages)
- 64KB message size limit, but used in conjunction with blobs can reach 200GB
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/storage/queues/)

## [Azure Service Bus Queues](https://azure.microsoft.com/en-us/services/service-bus/)
![service queue](http://microsoftintegration.guru/wp-content/uploads/2015/03/queue.png)
- [Getting started](https://docs.microsoft.com/en-us/azure/service-bus-messaging/service-bus-dotnet-get-started-with-queues)
- Queue size limited to 80GB
- 256KB message size limit
- Messages persisted for an unlimited amount of time
- Support for AMQP
- Support for dead lettering (automatically move to another queue if the message expires or client cannot consume a specific message)
- Support for transactions (handling a specific number of messages in the same transactions)
- Support for grouping multiple messages in the same session, ensuring a client will consume all the messages that are part of a specific session.
- Support to detect duplicate messages (unique messages)
- Messages can be consumed via "Peek and Lock" or "Receive and Delete".
- Support to control the access to messages
- Supports one-to-one delivery of messages
- Not built upon Azure Storage Queues
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/service-bus/)

## [Azure Service Bus Topics](https://azure.microsoft.com/en-us/services/service-bus/)
![service bus topics](http://microsoftintegration.guru/wp-content/uploads/2015/03/image2015-2-24-23-52-38.png)
- Supports one-to-many delivery of messages
  - Deliver the same message to multiple clients (ie. subscribers)
  - Basically an Enterprise Service Bus (ESB), allowing a publish/subscribe communication
- Supports up to 2,000 subscribers per topic
- Supports added a filter to each subscription
- Supports forwarding messages from a subscription to another queue
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/service-bus/)

## [Azure Event Hubs](https://azure.microsoft.com/en-us/services/event-hubs/)
![event hub](http://microsoftintegration.guru/wp-content/uploads/2015/03/Hub.png)

- Built upon Azure Service Bus, but with the special capability of ingesting up to 1M messages per second
- Constructed around a streaming concept
- Low latency
- Supports navigating between messages received, similar to a cursor
- Message retention of 1 day (able to store them up to 7 days?)
- Does not support dead letter queues, transactions, or TTL
- Useful for high volumes of message processing, like telemetry and IoT use cases
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/event-hubs/)

## [Azure IoT Hub](https://azure.microsoft.com/en-us/services/iot-hub/)
- [Pricing](https://azure.microsoft.com/en-us/pricing/details/iot-hub/)
- [Azure IoT Hub developer guide](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide)
- [Connect to Azure IoT Hub in browser (using AMQP over WebSockets)](https://blogs.msdn.microsoft.com/zhiqing/2017/03/14/connect-to-azure-iot-hub-in-browser-using-amqp-over-websockets/)
- [Web-based Azure IoT Hub Developer Tool](https://blogs.msdn.microsoft.com/zheli/2017/03/06/web-based-azure-iot-hub-developer-tool/)
  - https://azure-iothub.github.io/v2/
- [IoT DevTool](https://iotdevtool.com/)
  - [Developing Azure IoT Hub in browser](https://medium.com/@Sneezry/developing-azure-iot-hub-in-browser-a56804c571b)
- [iothub-explorer](https://github.com/Azure/iothub-explorer)
- Accessing over Web
  - [Azure IoT Hub : retrieving messages via browser-side javascript API](https://stackoverflow.com/questions/35910242/azure-iot-hub-retrieving-messages-via-browser-side-javascript-api/42874954)
  - [Using MQTT over Websockets on port 443](https://social.microsoft.com/Forums/azure/en-US/ca68041a-d098-4d11-b108-fe3c76420281/using-mqtt-over-websockets-on-port-443)
  - [Unable to connect Azure IoT Hub over AMQP using any custom library](https://social.microsoft.com/Forums/azure/en-US/d2a78704-a19d-485a-9856-c553e3021868/unable-to-connect-azure-iot-hub-over-amqp-using-any-custom-library)

## Azure Notification Hubs
Mobile push notifications

- [Microsoft Azure - Azure Notification Hubs: Best Practices for Managing Devices](https://msdn.microsoft.com/en-us/magazine/dn948105.aspx)
- [Azure Notification Hubs - Should I save the device token in my server?](https://stackoverflow.com/questions/29679529/azure-notification-hubs-should-i-save-the-device-token-in-my-server)
- [Push notification flow with Azure Notification Hubs](https://dzimchuk.net/push-notification-flow-with-azure-notification-hubs/)
- [Azure Notification Hubs Notify Users for Android with .NET backend](https://docs.microsoft.com/en-us/azure/notification-hubs/notification-hubs-aspnet-backend-gcm-android-push-to-user-google-notification)
