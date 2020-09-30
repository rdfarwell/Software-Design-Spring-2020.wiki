[Home](Home)

# Problem Statement

Your encrypting suite should have three programs: A key generator, an encryptor, and decryptor. The key generator should allow the user to generate a key file with a specified number of n values. The encrypting program should ask the user for the location of the key file, and the message and then should output a file containing the encrypted text and update the current position of the key file. The decryptor should prompt the user to specify the location of the key file and the location of the encrypted text file, and display the decrypted text. If you would like to exit, enter 4 while on the main menu.

# User Documentation

When the program starts, the user will be faced with a menu interface in which they have three options: Generate key file, Encrypt message, Decrypt message. The menu will repeat until a valid input is entered.

### Generate key file

The user will be asked to input the number of keys (less than 250) that they want in their key file. A new file will be generated called 'key.txt' and the user is returned to the main menu.

### Encrypt message

The user will be asked for a key file location and then a message (less than 1000 characters). Upon entering, a new file called 'encryptedMessage.txt' will be created and the user is returned to the main menu.

### Decrypt message

The user will be asked for a key file location and an encrypted message file location. Upon entering, the decrypted message will be displayed in the terminal and the user is returned to the main menu.

# Developer Documentation

The program consists of one main class, `OneTimePad`. This class is a menu that waits for a valid input and calls a subsequent class method depending on the choice entered.

If the user chooses the key generator option, the class method `KeyGenerator.generator` is called. This method takes in a number of desired keys and generates a 'key.txt' file.

If the user selects the encryption option, the class method `Encrypt.encryptor` is called. This method takes in a key file location and a message from the user. Inside `Encrypt.encryptor`, a new `ReadKeyFile` object is created. This object stores the starting position of the key file, the array of keys, and the length of the array. Upon completion of the method, a new encrypted message file 'encryptedMessage.txt' is created.

If the use selects the decryption option, the class method `Decrypt.decryptor` is called. This method takes in a key file location and an encrypted message file location from the user. This method creates a new 'ReadKeyFile' object that is used to get the key array. This method also calls the 'KeyGenerator.update' class method to update the new key position that the message left off on. Upon completion of 'Decrypt.decryptor', the decrypted message is displayed in the terminal to the user.

### UML Diagram

![uml_diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Spring-2020/master/oral_exam1/S102_OneTimePad_Hard/OneTimePad_Hard_UML_Diagram.png)

# Source Code

[Source Code](https://github.com/rdfarwell/Software-Design-Spring-2020/tree/master/oral_exam1/S102_OneTimePad_Hard/src)