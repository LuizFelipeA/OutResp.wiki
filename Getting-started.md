## What is OutResp?
OutResp is a response wrapper! Every API has to return values, and it is a good practice to settle a response pattern, so the client knows what to expect from consuming your API. 
Besides, OutResp also provides ways to handle returns within the application workflow by adding notifications, messages, and verification.

Cool huh?
So if you are looking for a package that will help you with that, OutResp is perfect!

## How does it work?
You can do some cool things with OutResp; let's check them?

### Responses
The only thing you need to do to use OutResp is use OutRespContract which is an abstraction that contains all the methods you need to fulfill your response; let's take a look at the code and see what it looks like.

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
Using the example above, you can see that it is possible to declare a Failure and a Success response adding to it Status Code, Message (or messages), and a dynamic value; but you haven't seen all of OutResp can provide. It also can help you with your workflow within your application.

### Success Response
Here's an example of how you can declare a success response using OutResp. The success response provides by default status code equals to 200-OK and `IsSuccess` properties is equals to `true`.
```csharp
void SubmitUser()
{
    var response = OutRespContract
        .Success<dynamic>()
        .AddMessage("Success message")
        .AddValue(
            new
            {
                Data = ...
            });

    if(response.IsSuccess)
        Console.WriteLine($"User submitted. {response.Messages}");
    else
        Console.WriteLine($"Error: {response.Messages}");
}
```

### Failure Response
Below you can see how to use the failure response. The failure response provides by default status code equals to 400-BadRequest and the properties `IsSuccess` is equals to `false`.
```csharp
void SubmitUser()
{
    var response = OutRespContract
        .Failure<dynamic>()
        .AddMessage("Something went wrong!")
        .AddValue(
            new
            {
                Data = ...
            });

    if(response.IsSuccess)
        Console.WriteLine($"User submitted. {response.Messages}");
    else
        Console.WriteLine($"Error: {response.Messages}");
}
```

### Simple Responses
If you don't want to send a data in your response _**Simple Responses**_ are perfect for you! With OutResp Simple Responses we can declare a response in just one line and OutResp will take care of the rest setting `Failure` or `Success` default values; cool huh? Here's how you can use it.
```csharp
IOutResp ValidateName(string name)
{
    if(string.IsNullOrEmpty(name))
        return OutRespContract.Failure();

    return OutRespContract.Success();
}
```

### Notifications
Notifications are for those moments where you want to have better control under you workflow. Using notifications you can log things and do validations in your workflow. Notifications won't be displayed in the final response! With that said, let's see how to implement it.
```csharp
```


### Fail validations