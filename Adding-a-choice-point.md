_A choice-point is a conditional state in the state transition table which is used to make decisions._

## Add a choice-point

To add a choice-point to the table, the component's `addChoicePoint()` method can be called.

```cpp
void addChoicePoint( const std::string& choicePointName,
                     const FcmSttEvaluation& evaluationFunction)
```

Before adding the new choice-point, check if it already exists. If the choice point exists, a runtime error is thrown, printing the choice-point name.

When the choice-point does not exist yet, the choice-point can be added.

The `addChoicePoint()` method is not called directly, but instead the `FCM_ADD_CHOICE_POINT` macro is used which takes two arguments: the choice-point (i.e. name) and the evaluation. The evaluation is a lambda function that is executed when the state is entered. Inside the evaluation, the state variables can be used to make a decision.

```cpp
#define FCM_ADD_CHOICE_POINT(CHOICE_POINT, EVALUATION)
```

Consider the example where a choice-point is defined to check whether a server is whitelisted.

```cpp
FCM_ADD_CHOICE_POINT( "Correct Server?",
{
    // Determine whether the server is in the whitelist.
    auto it = std::find(serverWhitelist.begin(),
                        serverWhitelist.end(), serverId);

    return it != serverWhitelist.end();
});
```