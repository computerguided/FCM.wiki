_In some cases, a Functional Component might need to handle a switch statement. This can be implemented by adding a transition for each case. However, this makes the state diagram and state transition table less straightforward. The following describes an alternative method of handling this situation._

## Example

Consider an example in which a component sends a request on a specific interface – for example after it is connected to a remote server – and then receives a response with a `status` parameter indicating whether the request was “Accepted”, “Rejected” or “Pending”.

Depending on the value of the `status` parameter, the behavior of the component will differ. A possible state diagram can be as shown below.

![](https://www.plantuml.com/plantuml/img/PP51Qm8n48Nlyok6FHRy0Ts3LOI2boBRazGYOJEqQTr9J4Qa5V-xoPgmgrv2tfllJHva5aHvENGx-3QQa3edVwWfjDuuCPO1mgzXfxpgSEwzFU8945yjoxlv9to6SoH42U5IxoXVvqTbnF1NGy5P3eGgO5NC3HUxAdZRaXFIMQw8TUJkL9QBrRRW_TQ6zWSAik7YlbG3cREtO3OZ1nzFdpYPNfj3EfDwA5_ZmZ9J6vSlMGCy034qhbLZVgi93c0ycQJr0xQcS3kUZalN-6RxU35Ikg6VliXrUZSSacappAAC7ti1)

Note that the evaluation functions of the choice-points check the `status` parameter of the last message.

While this works, the disadvantage of this method is that if a certain value of the checked parameter is not handled, the processing will end-up at the “No” transition of the last choice-point. Also, if there is a larger number of possible values that need to be considered, the state diagram becomes cluttered.

## Internal interface

Another way of doing this is to create an internal interface that defines a message for each possible value of the `status` parameter, which (in this example) is specified as an enum.

```cpp
enum StatusValue
{
    ACCEPTED, PENDING, REJECTED
};

FCM_SET_INTERFACE( Responses,
    FCM_DEFINE_MESSAGE( AcceptedInd );
    FCM_DEFINE_MESSAGE( PendingInd  );
    FCM_DEFINE_MESSAGE( RejectedInd );
    FCM_DEFINE_MESSAGE( ErrorInd    );
);
```

This interface can then be connected on both ends for the component.

```cpp
FCM_CONNECT_INTERFACE(Responses, Requester, Requester);
```

This can be depicted in the component diagram as shown below.

![](https://www.plantuml.com/plantuml/img/JOun3i9030Hxly8b53o00YbL95fuWNKiAEBE5yvEGH1_nw8ufLkDPbSxc4lpfMIovwIpD2cSQfchGltgxmnkI2xwoDWe7s8-gwFT9M6ieKuh-CH7-XBjzdo1nOJ1YFfQmDS2Yn9HZtpOk3tzQPS7w2qU_W00)

Using the ‘internal’ interface, the (part of the) state diagram can be changed as shown below.

![](https://www.plantuml.com/plantuml/img/TPAzJWCn48JxVOfLIgGy05T4EKKWfKD72HIMlGg6tDhnRXG1ohl7zsDGk4lZdz5yzepbjQX9UcptyEuT8RLHlz2HsEIZ-i00ykavccHQh5CA9_m1nCV0-ko_2U_Xd1rgb73hzZGkwvFnwddNaCJ0GcW45qLyvI8lHljJ2fP4_WD_yXIfhQMevCe9n2xxPdSFENK2UBbxm-LgI0dTsEqcGIlS16Qo-UWjEu298KCpSIjiw70aqKOYm8nXsLqsPkxTWoxLRv4RqDZbYYdzRY0DVVG5hfWYpgTR3Q-KYNxkgyCwNvC_nWK0)

In the “RequestRsp” transition the value of the parameter is checked and the corresponding message is sent.

```cpp
switch message->status 
{
    case ACCEPTED:
        FCM_PREPARE_MESSAGE(acceptedInd, Responses, AcceptedInd);
        FCM_SEND_MESSAGE(acceptedInd);
        break;
    case PENDING:
        FCM_PREPARE_MESSAGE(pendingInd, Responses, PendingInd);
        FCM_SEND_MESSAGE(pendingInd);
        break;
    case REJECTED:
        FCM_PREPARE_MESSAGE(rejectedInd, Responses, RejectedInd);
        FCM_SEND_MESSAGE(rejectedInd);
        break;
    default:
        FCM_PREPARE_MESSAGE(errorInd, Responses, ErrorInd);
        FCM_SEND_MESSAGE(errorInd);
        break;
}
```