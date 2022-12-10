There are many steps to properly performing DES encryption. This page will detail what we need to do and how we approached each step.

## Getting a cipher/key

We need to get a 64 bit code/key/cipher from the user to use to encrypt a data string. Once we have this 64 bit key we will start by dropping every 8th bit which then results in a 56 bit key that can be used in further steps.

If the key provided is not 64 bits in length we will need to pad it out to the proper length or if it is too long we will need to cut it down to 64 bits of information to use.

## Creating subkeys

Once we have a key either the one that we code in for the project to start with or one provided by a user we must use it to create subkeys.

The first step in creating the subkeys is to apply a permutation referred to as PC-1 which reorders the information according to the following table that is read from left to right and top to bottom


+----------------------------------+
|               PC-1               |
+----------------------------------+
| 57 | 49 | 41 | 33 | 25 | 17 | 9  |
| 1  | 58 | 50 | 42 | 34 | 26 | 18 |
| 10 | 2  | 59 | 51 | 43 | 35 | 27 |
| 19 | 11 | 3  | 60 | 52 | 44 | 36 |
| 63 | 55 | 47 | 39 | 31 | 23 | 15 |
| 7  | 62 | 54 | 46 | 38 | 30 | 22 |
| 14 | 6  | 61 | 53 | 45 | 37 | 29 |
| 21 | 13 | 5  | 28 | 20 | 12 | 4  |
+----------------------------------+




These then get a number of bit shifts applied to them to create 16 sub keys for each that will be used to encrypt our data.