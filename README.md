# Lab-Exercise---6---Pseudorandom-Number-Generation
Aim:

Implementation of Pseudorandom Number Generation Using Standard library

Design Steps:

Step 1:
Import the secrets module: This module provides cryptographyically secure random functions.

Step 2:
Generate a secure random integer: Use secrets.randbelow(n) to get a random integer between 0 and n-1.

Step 3:
Generate a secure random number with a specific bit length: Use secret.randbits(bit length) to generate a random number with a given number of bits.

Step 4:
Generate a secure random token(hexadecimal): Use secrets.token_hex(nbytes) to generate a secure random token in hex format. The nbytes parameter specifies the number of bytes and the result will be a string with twice that number of hex characters.

Step 5:
Display or use the generated random values: Print or use the generated values for your cryptographic needs.

Program:

```
import random

minimum = int(input("Enter minimum value: "))
maximum = int(input("Enter maximum value: "))

numbers = list(range(minimum, maximum + 1))

random.shuffle(numbers)

print("Random numbers between", minimum, "and", maximum, "are:")

for num in numbers:
    print(num, end=" ")
```
Output:

<img width="425" height="212" alt="Screenshot 2026-11-21 143537" src="https://github.com/user-attachments/assets/93777a9b-9d9d-44cc-aa0a-7c0688f98de1" />

<img width="693" height="217" alt="Screenshot 2026-11-21 143545" src="https://github.com/user-attachments/assets/f7c09bd9-9b31-4941-8243-56c5ede56d5c" />

Result:

Thus Pseudorandom Number Generation Using Standard library has been executed successfully.
