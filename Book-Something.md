### Page contents
[&ndash;&nbsp;&nbsp; When to use this pattern](#When-to-use-this-pattern)<br>
[&ndash;&nbsp;&nbsp; Possible flows](#Possible-flows)<br>
[&ndash;&nbsp;&nbsp; Service requirements](#Service-requirements)<br>
[&ndash;&nbsp;&nbsp; Live example](#Video-of-live-example)<br>

<hr width="40%">

## When to use this pattern:

There are two possible scenarios to use this Service Pattern. They are both similar apart from one step.<br>

  * Scenario 1:&nbsp; Book an appointment with a service that **does** require an upfront payment.<br>
  * Scenario 2:&nbsp; Book an appointment with a service that **does not** require payment.

The differing step is that the service may or may not require payment from the user. Therefore the ‘Pay’ design pattern will be dropped if not necessary. This can be seen in the Pattern flow below.

<br>

## Possible flows:

<a href="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Book%20Something%20(with%20pay)_Flow.png" title="View larger image">
<img height="260" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Book%20Something%20(with%20pay)_Flow.png"/></a><br>

<br>

[User Details](insert link here) &nbsp;>&nbsp; Eligibility Questions &nbsp;>&nbsp; [Check](insert link here) &nbsp;>&nbsp; [Book](insert link here) &nbsp;>&nbsp; [Pay](insert link here) &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here) &nbsp;>&nbsp; [Manage](insert link here) &nbsp;>&nbsp; [Notify](insert link here)<br>

[insert links to design pattern pages]

***

<a href="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Book%20Something%20(without%20pay)_Flow.png" title="View larger image">
<img height="260" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Book%20Something%20(without%20pay)_Flow.png"/></a><br>
<br>
[User Details](insert link here) &nbsp;>&nbsp; Eligibility Questions &nbsp;>&nbsp; [Check](insert link here) &nbsp;>&nbsp; [Book](insert link here) &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here) &nbsp;>&nbsp; [Manage](insert link here) &nbsp;>&nbsp; [Notify](insert link here)<br>

[insert links to design pattern pages]

<br>

## Service requirements

1.	&nbsp;&nbsp;Must know what details you need to collect from the user <br>

2.	&nbsp;&nbsp;The service must be willing and able to send notifications to their users 
3.	&nbsp;&nbsp;Must know all the info you need to gather from the user in order to offer them the service, &nbsp;&nbsp;including  personal details
4.	&nbsp;&nbsp;Must have the booking system already implemented
5.	&nbsp;&nbsp;Must understand how the booking system works
6.	&nbsp;&nbsp;Must know of any unique booking restrictions/rules
7.	&nbsp;&nbsp;Must know the days that your appointments are on
8.	&nbsp;&nbsp;Must know the start times for your appointments
9.	&nbsp;&nbsp;Must know the length of their appointments
10.	&nbsp;&nbsp;Must be able to represent appointments in a calendar style format
11.	&nbsp;&nbsp;Cannot offer re-occurring appointments
12.	&nbsp;&nbsp;Must be okay with only accepting upfront payments (if payment required)
13.	&nbsp;&nbsp;Must be able to accept online payments (if payment required)
14.	&nbsp;&nbsp;Must know the pricing for your service (if payment required)
15.	&nbsp;&nbsp;Must have an idea of how the user can cancel/rearrange their appointment
16.	&nbsp;&nbsp;Must have a refund policy in place (if payment required)

<br>

## Video of live example:

[Insert video here]<br>
[Use a screenshot as the link image]<br>
[Store in Buto]

<br>


