_A choice-point is a conditional state in the state transition table which is used to make decisions._

## Add a choice-point

To add a choice-point to the table, the component's `addChoicePoint()` method can be called.

```cpp
void addChoicePoint( const std::string& choicePointName,
                     const FcmSttEvaluation& evaluationFunction)
```

Consider the example where a choice-point is defined to check whether a server is whitelisted.

```cpp
addChoicePoint("Correct Server?", [this]()
{
    // Determine whether the server is in the whitelist.
    auto it = std::find(serverWhitelist.begin(),
                        serverWhitelist.end(), serverId);

    return it != serverWhitelist.end();
});
```