## What is OutResp?
OutResp is a response wrapper! Every API has to return values, and it is a good practice to settle a response pattern, so the client knows what to expect from consuming your API. 
Besides, OutResp also provides ways to handle returns within the application workflow by adding notifications, messages, and verification.

Cool huh?
So if you are looking for a package that will help you with that, OutResp is perfect!

## How does it work?
You can do some cool things with OutResp; let's check them?

### Responses
The first thing you need to do to use OutResp is import OutResp so you can access the OutRespContract abstraction.

Here's an example of a successful response.
```csharp
public IOutResp ValidateName(string name)
{
    if(string.IsNullOrEmpty(name))
        return OutRespContract
            .Failure<dynamic>()
            .AddStatusCode(HttpStatusCode.BadRequest)
            .AddMessage("Invalid name.");


    return OutRespContract
        .Success<dynamic>()
        .AddStatusCode(HttpStatusCode.OK)
        .AddMessage("Valid name.")
        .AddValue(
            new
            {
                Data = ...
            });
}
```

### Simple Responses

### Notifications

### Fail validations