## Content

# When to use this pattern:

There are two possible scenarios to use this Service Pattern. They are both similar apart from one step.<br>

  * Scenario 1:&nbsp; Book an appointment with a service that **does** require an upfront payment.<br>
  * Scenario 2:&nbsp; Book an appointment with a service that **does not** require payment.

The differing step is that the service may or may not require payment from the user. Therefore the ‘Pay’ design pattern will be dropped if not necessary. This can be seen in the Pattern flow below.

# Possible Flows:

<img width="800" height="260" src="https://user-images.githubusercontent.com/61008571/75243690-40c2c680-57c2-11ea-981e-4e8b3fcc911e.png"/><br>
<br>
[User Details] &nbsp;>&nbsp; [Eligibility Questions] &nbsp;>&nbsp; [Check] &nbsp;>&nbsp; [Book] &nbsp;>&nbsp; [Pay] &nbsp;>&nbsp; [Success, Error/Endpoint] &nbsp;>&nbsp; [Manage] &nbsp;>&nbsp; [Notify]

***
<img width="600" height="260" src="https://user-images.githubusercontent.com/61008571/75243699-45877a80-57c2-11ea-8d40-e0ea61998c50.png"/><br>
<br>
[User Details] &nbsp;>&nbsp; [Eligibility Questions] &nbsp;>&nbsp; [Check] &nbsp;>&nbsp; [Book] &nbsp;>&nbsp; [Success, Error/Endpoint] &nbsp;>&nbsp; [Manage] &nbsp;>&nbsp; [Notify]