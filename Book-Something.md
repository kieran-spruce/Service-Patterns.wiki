### Page contents
[&mdash;&nbsp;&nbsp; When to use this pattern](#When-to-use-this-pattern)<br>

[&mdash;&nbsp;&nbsp; Possible flows](#Possible-flows)<br>

[&mdash;&nbsp;&nbsp; Service requirements](#Service-requirements)<br>

[&mdash;&nbsp;&nbsp; Live example](#Video-of-live-example)<br>

<hr width="40%">

## When to use this pattern:

There are two possible scenarios to use this Service Pattern. They are both similar apart from one step.<br>

  * Scenario 1:&nbsp; Book an appointment with a service that **does** require an upfront payment.<br>
  * Scenario 2:&nbsp; Book an appointment with a service that **does not** require payment.

The differing step is that the service may or may not require payment from the user. Therefore the ‘Pay’ design pattern will be dropped if not necessary. This can be seen in the Pattern flow below.

<br>

## Possible flows:

<img width="800" height="260" src="https://user-images.githubusercontent.com/61008571/75243690-40c2c680-57c2-11ea-981e-4e8b3fcc911e.png"/><br>
<br>
[User Details] &nbsp;>&nbsp; [Eligibility Questions] &nbsp;>&nbsp; [Check] &nbsp;>&nbsp; [Book] &nbsp;>&nbsp; [Pay] &nbsp;>&nbsp; [Success, Error/Endpoint] &nbsp;>&nbsp; [Manage] &nbsp;>&nbsp; [Notify]<br>

[insert links to design pattern pages]

***
<img width="600" height="260" src="https://user-images.githubusercontent.com/61008571/75243699-45877a80-57c2-11ea-8d40-e0ea61998c50.png"/><br>
<br>
[User Details] &nbsp;>&nbsp; [Eligibility Questions] &nbsp;>&nbsp; [Check] &nbsp;>&nbsp; [Book] &nbsp;>&nbsp; [Success, Error/Endpoint] &nbsp;>&nbsp; [Manage] &nbsp;>&nbsp; [Notify]<br>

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

<a href="https://github.com/kieran-spruce/Service-Patterns/wiki/Service-Patterns-Overview" title="Previous Page">

<img align="left" width="100px" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/previous%20button.png"></a>

<a href="https://github.com/kieran-spruce/Service-Patterns/wiki/Pay-for-Something" title="Next page">

<img align="right" width="100px" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Next%20button.png" alt="go to next page"></a>
