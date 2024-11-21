_The interface of a component can be multiplied in case more than one component needs to be connected to the interface._

## Example

An example of a component that needs to be connected to multiple clients is given in the figure below.

![](https://www.plantuml.com/plantuml/img/PP2n2i8m48RtUugZamw5PdGGAeBW9eYJY1pjAS4qASavgFZkXbf3r37tVVn_xkeWvENQ6GWNRNlor67ZkjvPjhALcs7qt0ZPi-5CUG3YsWhx4pMySb7LTyOvpk09C9dYhcz9-5WX1IpUZtrrA3AaSgGYWbIBYxRJLWVn9Cvdymtvm7vCNHeTPqFgdw5oOmZ_YiGoVV0N63v9eWeWBLAcTaWRZFQd5A1csyPRlW00)

## Simplified diagram

This diagram can be simplified as shown in the figure below.

![](https://www.plantuml.com/plantuml/img/LSyz2y9030RWFRyYTDAXYvk3K144Dw4uYKDeenpUvKekWX_qltjggRg5v7qVI9MCr2x1GpexwKWfO1D35uN5QhjvHkN6I4wUVo8FGDo8iHwfuNNCKNTdNE0SUe2nZyisE779b2mgZ13Ehbd8n6IAkwubOwI4nMVS7ufy-HfRqiJw3goyovlYrVoJiHoOV1YySkX1Zr2njFd39m00)

When in this example the “Administrator” component wants to send a message to a specific “Client”, the index must be specified as an argument in the `FCM_SEND_MESSAGE` macro as shown in the transition code example below.

```cpp
FCM_PREPARE_MESSAGE(dataInd, Update, DataInd);
dataInd->data = pendingData;
FCM_SEND_MESSAGE(dataInd, clientIndex);
```