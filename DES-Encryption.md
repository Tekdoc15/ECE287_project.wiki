There are many steps to properly performing DES encryption. This page will detail what we need to do and how we approached each step.

## Getting a cipher/key

We need to get a 64 bit code/key/cipher from the user to use to encrypt a data string. Once we have this 64 bit key we will start by dropping every 8th bit which then results in a 56 bit key that can be used in further steps.

If the key provided is not 64 bits in length we will need to pad it out to the proper length or if it is too long we will need to cut it down to 64 bits of information to use.

## Creating subkeys

Once we have a key either the one that we code in for the project to start with or one provided by a user we must use it to create subkeys.

The first step in creating the subkeys is to apply a permutation referred to as PC-1 which reorders the information according to the following table that is read from left to right and top to bottom

|         PC-1         |
|----------------------|
| 57 49 41 33 25 17 9 |
| 1 58 50 42 34 26 18 |
| 10 2 59 51 43 35 27 |
| 19 11 3 60 52 44 36 |
| 63 55 47 39 31 23 15 |
| 7 62 54 46 38 30 22 |
| 14 6 61 53 45 37 29 |
| 21 13 5 28 20 12 4 |

After we have taken the 56 bit key and shifted the bits in accordance with the table above then we split the key into 2 28 bit parts and apply a series of left shifts on them, after doing this a total of 16 iterations we then put the 2 parts we split back together with their respective opposite pairs from each of the 16 iterations.

We then take each of those 16 56 bit subkeys that we have created and run them through a second permutation referred to as PC-2 which shifts the bits around again.


|       PC-2        |
|-------------------|
| 14 17 11 24 1 5 |
| 3 28 15 6 21 10 |
| 23 19 12 4 26 8 |
| 16 7 27 20 13 2 |
| 41 52 31 37 47 55 |
| 30 40 51 45 33 48 |
| 44 49 39 56 34 53 |
| 46 42 50 36 29 32 |

Once we have done that we have finished the prep work needed with the key and can start to work on the actual data that we want to encrypt.

The very first thing we do with the data that we are encrypting is run it through a Initial Permutation or IP which is again a set of bit shifts that follow a table that can be found below.


|           IP           |
|------------------------|
| 58 50 42 34 26 18 10 2 |
| 60 52 44 36 28 20 12 4 |
| 62 54 46 38 30 22 14 6 |
| 64 56 48 40 32 24 16 8 |
| 57 49 41 33 25 17 9  1 |
| 59 51 43 35 27 19 11 3 |
| 61 53 45 37 29 21 13 5 |
| 63 55 47 39 31 23 15 7 |

Once we have done this we divide the resulting string of 64 bits up into 2 32 bits sections that we can refer to as the left half and right half.

We will then start to take these two halves through a series of 16 XOR operations to generate a final encrypted string.

These XOR operations are done by first taking the right half string, expanding it to 48 bits following a bit pattern referred to as the E bit-selection table.


| E BIT-SELECTION TABLE |
|-----------------------|
| 32 1 2 3 4 5 |
| 4 5 6 7 8 9 |
| 8 9 10 11 12 13 |
| 12 13 14 15 16 17 |
| 16 17 18 19 20 21 |
| 20 21 22 23 24 25 |
| 24 25 26 27 28 29 |
| 28 29 30 31 32 1 |

