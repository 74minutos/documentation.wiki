This is very useful when you have to analyze tens of forms and all of them are hosted in Hubspot. You can identify all the submissions by form ID.

1. Create a Datalayer variable with GTM, with the value hs-form-guid.
![](https://user-images.githubusercontent.com/44582985/86118698-832e4400-bad1-11ea-9ed3-1ad86b9079f8.png)
2. Create a Custom Event trigger with the value hubspot-form-success
![](https://user-images.githubusercontent.com/44582985/86118903-d1434780-bad1-11ea-9f8f-55af76e8f9d3.png)
3. NOw you have to create 2 tags, one with the listener, and another one with the event. The one with the listener is a custom html tag that triggers on all pages and includes this code:
<script type="text/javascript">
  window.addEventListener("message", function(event) {
    if(event.data.type === 'hsFormCallback' && event.data.eventName === 'onFormSubmitted') {
      window.dataLayer.push({
        'event': 'hubspot-form-success',
        'hs-form-guid': event.data.id
      });
    }
  });
</script>
4. The one with the event has to have this configuration:
![](https://user-images.githubusercontent.com/44582985/86119230-621a2300-bad2-11ea-8b4f-04226204691a.png)

And triggers with the custom event trigger that we created before.

