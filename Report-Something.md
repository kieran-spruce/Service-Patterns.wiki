### Page contents
[&ndash;&nbsp;&nbsp; When to use this pattern](#When-to-use-this-pattern)<br>
[&ndash;&nbsp;&nbsp; Possible flows](#Possible-flows)<br>
[&ndash;&nbsp;&nbsp; Service requirements](#Service-requirements)<br>
[&ndash;&nbsp;&nbsp; Live example](#Video-of-live-example)<br>

<hr width="40%">

## When to use this pattern:

This pattern should be used when the users’ reason for commencing their online journey is to report one of the following: an asset, a person or an incident. The ‘thing’ the user has reported should be causing a nuisance or it simply needs to be sorted out.<br>

An example of this could be one of the following: Reporting an accident or injury in work, reporting some accumulated waste on private property, reporting a faulty street light or even reporting flooding in your local area.<br>

The potential scenarios we have identified are as follows:
   * Scenario 1:&nbsp; The user wants to report a council **asset** using a mapping tool.
   * Scenario 2:&nbsp; The user wants to report an **issue** on public or private property (non-council asset)
   * Scenario 3:&nbsp; The user wants to report an **incident**

<br>

## Possible flows:

**Scenario 1**: &nbsp;The user wants to report a council asset using a mapping tool.<br>
<br>
<a href="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Report%20Something%20(asset)_Flow.png" title="View larger image">
<img height="260" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Report%20Something%20(asset)_Flow.png"/></a><br>

<br>

[Report an asset](insert link here) &nbsp;>&nbsp; Eligibility Questions &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here) &nbsp;>&nbsp; [Manage](insert link here)<br>

[insert links to design pattern pages]

***

**Scenario 2**: &nbsp;The user wants to report an issue on public or private property (non-council asset).<br>
<br>
<a href="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Report%20Something%20(issue)_Flow.png" title="View larger image">
<img height="260" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Report%20Something%20(issue)_Flow.png"/></a><br>
<br>
[User Details](insert link here) &nbsp;>&nbsp; Eligibility Questions &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here) &nbsp;>&nbsp; [Manage](insert link here) &nbsp;>&nbsp; [Notify](insert link here)<br>
<br>

[insert links to design pattern pages]

***

**Scenario 3**: &nbsp;The user wants to report an incident.<br>
<br>
<a href="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Report%20Something%20(incident)_Flow.png" title="View larger image">
<img height="260" src="https://raw.githubusercontent.com/kieran-spruce/Service-Patterns/master/images/Report%20Something%20(incident)_Flow.png"/></a><br>
<br>
[User Details](insert link here) &nbsp;>&nbsp; Eligibility Questions &nbsp;>&nbsp; [Success, Error/Endpoint](insert link here) &nbsp;>&nbsp; [Document Upload](insert link here) &nbsp;>&nbsp; [Check](insert link here) &nbsp;>&nbsp; [Notify](insert link here)<br>
<br>

[insert links to design pattern pages]

<br>

## Service requirements

1.	&nbsp;&nbsp;Must know all the info you need to gather from the user in order to offer them the service, &nbsp;&nbsp;including  personal details<br>

2.	&nbsp;&nbsp;Must have your assets mapped on the ‘correct’ system
3.	&nbsp;&nbsp;Must be able to tell the user if the asset has already been reported
4.	&nbsp;&nbsp;Each asset must be able to be easily referenced
5.	&nbsp;&nbsp;Must have a case management system in place
6.	&nbsp;&nbsp;Must have staff in place to go and assess the report
7.	&nbsp;&nbsp;Must know if additional information is required. &nbsp;If so, must give option for user to give this &nbsp;&nbsp;information
8.	&nbsp;&nbsp;Must have ‘further contact’ option for after the user has made the report
9.	&nbsp;&nbsp;Must know the users next steps and be able to give these clearly
10.	&nbsp;&nbsp;Must know if image upload functionality is required or wanted
11.	&nbsp;&nbsp;Must have somewhere to store photos if required
12.	&nbsp;&nbsp;If necessary, must have process in place to flag the emergency services
13.	&nbsp;&nbsp;If necessary, must have suitable team management system(s) in place (rotas, chats, notify etc.)
14.	&nbsp;&nbsp;If necessary, must have an escalation process in place.


<br>

## Video of live example:

[Insert video here]<br>
[Use a screenshot as the link image]<br>
[Store in Buto]

<br>


