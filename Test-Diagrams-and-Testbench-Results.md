This is one of the original FSM diagrams that we drew up while working on how to implement the final designs.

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
This is a screensnip of the results of the testbench that was built to test the encryption algorithm and ensure that it was providing an output.

<img width="278" alt="Encryption Testbench" src="https://user-images.githubusercontent.com/11917221/206822199-cfd6fdd6-2233-4b9a-b2ad-f0cc0aefc5a1.png">

This is a screensip of the results of the testbench that was used for testing the decryption portion of the project, we used the output from the encryption testbench as the input for this test.

<img width="283" alt="Decryption Testbench" src="https://user-images.githubusercontent.com/11917221/206822230-13d871b5-d441-42af-a3d1-77a5fad4520b.png">

