h1. What is Mockey?

It's a "_I consume web services and I need to see what Develop/Test_" My Application development and testing tool (OK, it's written in Java, but you shouldn't care). It was built to help reduce the constraints of working with services, services being other applications your app may be interacting with over http/https. 

For more insight on its purpose, read [[http://blog.rufiao.com/2009/08/impersonator-pattern/]] and [[http://www.martinfowler.com/bliki/SelfInitializingFake.html
]]

h2. How Do I Use Mockey?

Here are some videos: 
* Intro to Mockey [[https://vimeo.com/58502864]]
* Working with Mockey Services set to Dynamic [[https://vimeo.com/58505296]]

Point your application to Mockey and then point Mockey to the 3rd party application. With Mockey in the middle, it will capture all the messages being exchanged between applications. After enough messages have been captured, make Mockey the end-point and explicitly tell it what messages to return. 

The cool thing is, you are no longer constrained by the 3rd party service to develop and test your code. 

h2. When Would I Consider Using Mockey? 

Here are a few reasons that made us build this thing: 

# *Client heavy application development.* Examples like single page apps in HTML with lots of JavaScript or native application development like iOS or Android. Mockey could be your sandbox, representing your production or QA server environment.
# *Consuming 3rd party web services.* A web service can change state or be temporarily unreachable or unstable. 
# *Dynamic flows*. Depending on the data being consumed, you want to test all your flows but the service provider doesn't have all possible scenarios you need to test your application. 
# *Sandbox*. The service you're consuming isn't always available, e.g. a development or testing service. Or, the service data state is unknown. 
# *Message inspection*. The application is not working properly. Is it you or the 3rd party? 