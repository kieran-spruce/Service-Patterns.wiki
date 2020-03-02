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
<img width="800" height="260" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Book%20Something%20(with%20pay)_Flow.png"/></a><br>

<br>

[User Details](insert link here) &nbsp;>&nbsp; [Eligibility Questions](insert link here) &nbsp;>&nbsp; [Check](insert link here) &nbsp;>&nbsp; [Book](insert link here) &nbsp;>&nbsp; [Pay](insert link here) &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here) &nbsp;>&nbsp; [Manage](insert link here) &nbsp;>&nbsp; [Notify](insert link here)<br>

[insert links to design pattern pages]

***

<a href="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Book%20Something%20(without%20pay)_Flow.png" title="View larger image">
<img width="600" height="260" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Book%20Something%20(without%20pay)_Flow.png"/></a><br>
<br>
[User Details](insert link here) &nbsp;>&nbsp; [Eligibility Questions](insert link here) &nbsp;>&nbsp; [Check](insert link here) &nbsp;>&nbsp; [Book](insert link here) &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here) &nbsp;>&nbsp; [Manage](insert link here) &nbsp;>&nbsp; [Notify](insert link here)<br>

[insert links to design pattern pages]

<br>

## Service requirements

1.	&nbsp;&nbsp;Must have the booking system already implemented<br>

2.	&nbsp;&nbsp;Must already be comfortable using the booking system
3.	&nbsp;&nbsp;Must offer one or more of the previously mentioned user needs
4.	&nbsp;&nbsp;Must be able to represent your appointments in a calendar style format
5.	&nbsp;&nbsp;Must know the dates that your appointments will be on
6.	&nbsp;&nbsp;The times of these appointments must also be known
7.	&nbsp;&nbsp;The booking restrictions must be clear (i.e. booking must be made within a specific time frame)
8.	&nbsp;&nbsp;Cannot offer re-occurring appointments

<br>

## Video of live example:

[Insert video here]<br>
[Use a screenshot as the link image]<br>
[Store in Buto]

<br>


