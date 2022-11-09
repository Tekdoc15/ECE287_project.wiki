There are many steps to properly performing DES encryption. This page will detail what we need to do and how we approached each step.

Step one: Creating subkeys

Once we have a key either the one that we code in for the project to start with or one provided by a user we must use it to create subkeys

If the key is not 64 bits in length we need to pad it out to the proper length, if it is longer than 64 bits in length it needs to be cut down to the proper length.

Once we have the proper length then we remap the 64 bits that we have dropping every 8th bit to create a 56 bit key that will then be split into two 28 bit sub keys.

These then get a number of bit shifts applied to them to create 16 sub keys for each that will be used to encrypt our data.