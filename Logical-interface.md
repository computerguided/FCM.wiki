_To be able to send “Yes” and “No” messages to handle choice-points, the “Logical” interface is defined by default._

```cpp
FCM_SET_INTERFACE( Logical,
    FCM_DEFINE_MESSAGE(Yes),
    FCM_DEFINE_MESSAGE(No)
);
```