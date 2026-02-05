# Caesar-Cipher-Encryption-Program
This is a python program that uses a Caesar Cipher to encrypt and decrypt messages. The user can shift letters forward to hide messages or shift them backwards to reveal the original text.

# The program asks the user for:
- Wether they want to encode(encrypt) or decode(decrypt) a message.
- The message they want to transform.
- A shift number (how many letters to move in the alphabet).

# How the program works:
- The program stores all lowercase letters of the alphabet in a list.
- A function is used to handle both encoding and decoding.
- If the user chooses decode, the shift number becomes negative so letters move backwards.
- The program goes through each letter in the users message.
- The shifted letters are joined together to for the final encrypted or decrypted message.
- The result is printed for the user.
- The user can choose to restart and try again.

# What I learnt:
- How to create and use functions.
- How to pass parameters into a function.
- How to use loops to go through each character text.
- How to use the modulo operator(%) to wrap around the alphabet.
- How encryption works at basic level.
- How to build programs that repeat using a while loop.
