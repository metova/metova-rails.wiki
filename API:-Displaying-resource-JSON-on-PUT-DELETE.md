Standard REST APIs do not return JSON for PUT/DELETE requests, they just render a blank `204` status code because the API consumer normally just needs to know if their changes were successful or if the resource deleted. The Rails responder follows this standard by default.

If you want to override this in order to save round trips, you can add this method to your controller (as a public method):

```
def display_resource_on_put_and_delete?
  true
end
```

Doing this will enable `Metova::Responders::DisplayResourceOnPutDeleteResponder` which will provide JSON on PUT and DELETE requests.