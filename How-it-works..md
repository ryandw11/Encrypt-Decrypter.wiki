The way this works is that letters are put into an array. Each character is assigned a number. 
# Encryption
During encryption a random number is picked. That random number represents a character. That character basically equals 'a'. ('a' cannot be picked by the random number). The character is basically used as an offset so a vector fills up in the character order that the array is in. That ends up with each letter equaling a different letter. (Ex. t=i or e=r). Now the computer goes through the string given by the message. It finds the character's location (int) in the array. The computer then gets the vector equivalent. It does that with every character in the string. It then outputs the message to the console.

# Decryption
The first letter in the encrypted messages means that the character 'a' equals that character. The computer than gets the place of the first character in the message and finds it's place in the array. Like during the encryption process the computer fills the vector up with characters. The computer then takes the message and finds the characters location in the vector. The location is then put into the array to get the original letter. The computer does this for every character. The computer then spits out the decrypted message.  

(This is just a basic explanation of what the computer is doing.)