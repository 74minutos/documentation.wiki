For this method we will use the first-party hubspot cookie and we will send this information to google analytics in order to create an accurate attribution model:

1. In GTM we create a first cookie variable with the name hubspotutk.
![](https://user-images.githubusercontent.com/44582985/86117568-917b6080-bacf-11ea-9c93-d06c24cf112e.png)
2. We create a tag that triggers with all the pages and sends an event to Google Analytics whose label will be the Hubspot Utk variable. It's important to remember to mark this event as a non-interaction hit (because if not, everytime a identified user visits the page without an interaction won't count as a bounce), and only to trigger once per page.
![](https://user-images.githubusercontent.com/44582985/86118042-61808d00-bad0-11ea-9f04-4e12157c5a1d.png)

We can also store this value as a custom dimension in analytics.
