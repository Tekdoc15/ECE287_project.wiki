```mermaid
stateDiagram-v2
    [*] --> Start
    Start --> Encrypt
    Encrypt --> Wait
    state BigOrSmall <<choice>>
    Wait --> BigOrSmall
    BigOrSmall --> Display: Show chosen msg 
    BigOrSmall --> Input: Time for user to type
    Display --> Wait
    Input --> Wait
    
```