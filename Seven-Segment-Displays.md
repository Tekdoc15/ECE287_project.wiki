The DE2-115 has 8 seven segment displays that we chose to use as our visual output to the user to display information.

## Limitations

A 7 segment display excel at displaying numbers and a limited number of letters so we had to restrict output on the displays to hexadecimal values instead of being able to display the full alphabet.

A 64 bit value when converted to hexadecimal needs 16 hexadecimal values to properly represent the 64 bit value but with only 8 displays we can only display half of the value at a time and will have to cycle or allow the user to select what part of a value they are looking at at any given time.

## Design

We used a case statement in an always block that updated anytime one of the values being displayed or any of the inputs for the case statement were changed. This case statement displayed information as follows:

000: LSB portion of the encrypted string that we predefined in code  
001: MSB portion of the encrypted string that we predefined in code  
010: LSB portion of the decrypted string that we predefined in code  
011: MSB portion of the decrypted string that we predefined in code  
  
100: LSB portion of the encrypted string that was input by the user on the keyboard  
001: MSB portion of the encrypted string that was input by the user on the keyboard  
110: LSB portion of the decrypted string that was input by the user on the keyboard  
111: MSB portion of the decrypted string that was input by the user on the keyboard  

## Project Misses

We realized at time of project demo that we should have also included an option to allow for the user to select and see what the key was being used, we did program this in and take video of that for the video demo that is linked on the min page of this wiki and in the repository wiki but this was a oversight on our part.