### Page contents
[&ndash;&nbsp;&nbsp; When to use this pattern](#When-to-use-this-pattern)<br>
[&ndash;&nbsp;&nbsp; Possible flows](#Possible-flows)<br>
[&ndash;&nbsp;&nbsp; Service requirements](#Service-requirements)<br>
[&ndash;&nbsp;&nbsp; Live example](#Video-of-live-example)<br>

<hr width="40%">

## When to use this pattern:

This pattern should be used when the users’ reason for commencing their online journey is to apply for a service that they believe they are eligible for. It is then up to the service and/or the rules that the service has put in place to decide if the user is eligible for that service.<br>

Examples of this could include the following: Applying to become a foster carer, applying to receive a form of care i.e. domiciliary care, apply for a blue badge or applying for a dropped kerb.<br>

As you can see, there are varying degrees of complication here and in most circumstances another service would follow on from this one. Unless the application was unsuccessful.<br>

There are two scenarios for this service pattern. They are both similar apart from one discerning trait.<br>
   * Scenario 1:  &nbsp;Applying for a service in order to determine eligibility and **not needing** to provide additional information after the first submission.<br>
   * Scenario 2:  &nbsp;Applying for a service in order to determine eligibility and **needing** to provide additional information after the first submission.


<br>

## Possible flows:

<a href="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Apply%20for%20something%20(no%20extra)_Flow.png" title="View larger image">
<img height="260" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Apply%20for%20something%20(no%20extra)_Flow.png"/></a><br>

<br>

Eligibility Questions &nbsp;>&nbsp; [User Details](insert link here) &nbsp;>&nbsp; [Manage](insert link here) &nbsp;>&nbsp; [Check](insert link here) &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here) &nbsp;>&nbsp; [Notify](insert link here)<br>
<br>
[insert links to design pattern pages]

***

<a href="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Apply%20for%20something%20(extra)_Flow.png" title="View larger image">
<img height="260" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Apply%20for%20something%20(extra)_Flow.png"/></a><br>
<br>
Eligibility Questions &nbsp;>&nbsp; [User Details](insert link here) &nbsp;>&nbsp; [Manage](insert link here) &nbsp;>&nbsp; [Check](insert link here) &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here) &nbsp;>&nbsp; [Notify](insert link here) &nbsp;>&nbsp; Eligibility Questions &nbsp;>&nbsp; [Document Upload](insert link here) &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here)<br>
<br>
[insert links to design pattern pages]

<br>

## Service requirements

1.	&nbsp;&nbsp;Must know all the info you need to gather from the user in order to offer them the service, &nbsp;&nbsp;including  personal details<br>

2.	&nbsp;&nbsp;Must be able to try to automate by using yes/no/data answers instead of open questions
3.	&nbsp;&nbsp;Must know if they want the user to be able to pause their application progress
4.	&nbsp;&nbsp;If required, must know their refund policy
5.	&nbsp;&nbsp;Must know how they want to inform the user of the decision
6.	&nbsp;&nbsp;Must be okay with the user tracking application progress in MyAccount
7.	&nbsp;&nbsp;Must know your SLA’s
8.	&nbsp;&nbsp;If required, must be able to accept upfront online payments
9.	&nbsp;&nbsp;Must know of any possible legislation impacts
10.	&nbsp;&nbsp;Must have a way of storing/processing uploaded documents
11.	&nbsp;&nbsp;Must know what users next steps should be based on the possible answers given
12.	&nbsp;&nbsp;Need to have a case management system in place
13.	&nbsp;&nbsp;Must know all potential evidence required
14.	&nbsp;&nbsp;Must have a plan if more information is required
15.	&nbsp;&nbsp;Must have a decision matrix for answers to the questions (to determine what needs to be asked and what the outcomes could occur) 

<br>

## Video of live example:

[Insert video here]<br>
[Use a screenshot as the link image]<br>
[Store in Buto]

<br>


