# Caesar Cipher

## 1. Project Title

Caesar Cipher

## 2. Description

Caesar Cipher is a simple encryption and decryption project developed using Python.

It works by shifting each letter of a message by a fixed number of positions in the alphabet.

For example, with a shift value of 3:

HELLO → KHOOR

The encrypted message can then be decrypted using the same shift value.

## 3. Objective

The main objective of this project is to understand the basic concept of encryption and decryption using the Caesar Cipher technique.

## 4. Technologies Used

- Python
- Visual Studio Code

## 5. Features

- Encrypts text using a shift value.
- Decrypts the encrypted text.
- Supports uppercase letters.
- Supports lowercase letters.
- Preserves spaces and special characters.
- Simple command-line interface.

## 6. How It Works

The program asks the user to enter:

1. A message
2. A shift value

The program then:

1. Reads the message.
2. Shifts each alphabetic character.
3. Displays the encrypted message.
4. Decrypts the encrypted message.
5. Displays the original message again.

## 7. Example

Input:

Message:
HELLO

Shift:
3

Output:

Original Message: HELLO
Encrypted Message: KHOOR
Decrypted Message: HELLO

## 8. Project Structure

Caesar-Cipher/
│
├── caesar_cipher.py
├── README.md
└── screenshots/

## 9. How to Run

Open the project folder in Visual Studio Code.

Open the terminal and run:

py caesar_cipher.py

Enter the message when prompted.

Then enter the shift value.

## 10. Sample Output

========================================
          CAESAR CIPHER
========================================
Enter your message: HELLO
Enter shift value: 3

Original Message : HELLO
Encrypted Message: KHOOR
Decrypted Message: HELLO
========================================

## 11. Advantages

- Easy to understand and implement.
- Demonstrates the basic concept of encryption.
- Requires no external Python libraries.
- Useful for learning fundamental cryptography concepts.

## 12. Limitations

- Caesar Cipher is not secure for protecting real confidential information.
- There are only 26 possible shifts for the English alphabet.
- It can be easily broken using brute-force or frequency analysis.

## 13. Learning Outcomes

Through this project, we learn:

- Basic encryption and decryption.
- Python functions.
- Strings and loops.
- Character manipulation.
- The use of ASCII/Unicode character values.
- Basic cryptography concepts.

## 14. Conclusion

The Caesar Cipher project demonstrates how a simple substitution cipher can be used to encrypt and decrypt text. It provides a basic introduction to cryptography and helps understand how encryption algorithms transform information.

## 15. Author

K. Jyothsna