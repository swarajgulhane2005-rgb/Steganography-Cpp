# Steganography - C++

## 📌 Overview

This project is a C++ implementation of an Image Steganography system that hides a secret file inside a BMP image and later extracts the hidden file from the encoded image.

The project uses **LSB (Least Significant Bit) based encoding** to store secret data inside the image bytes.

This project was developed by porting the Steganography project from **C to C++**, with the implementation organized using C++ classes and separate Encode and Decode modules.

---

## ✨ Features

* Encode a secret file into a BMP image
* Decode the hidden file from an encoded BMP image
* BMP header handling
* LSB based data hiding
* Magic string verification
* Secret file extension storage
* Secret file size storage
* Capacity checking before encoding
* Binary file handling
* Separate Encode and Decode classes
* Command-line based user interface

---

## 🛠️ Technologies Used

* C++
* OOP Concepts
* File Handling
* Binary File Operations
* LSB (Least Significant Bit)
* GCC Compiler
* Linux / WSL
* BMP Image Format

---

## 📂 Project Structure

```text
Steganography-Cpp
│
├── main.cpp
├── steganography.cpp
├── steganography.h
│
├── encode.cpp
├── encode.h
│
├── decode.cpp
├── decode.h
│
├── beautiful.bmp
├── secret.txt
├── output.bmp
├── decoded.txt
│
├── README.md
├── LICENSE
└── .gitignore
```

---

## ⚙️ How It Works

### 🔐 Encoding

The encoding process follows these steps:

1. Takes a source BMP image.
2. Takes the secret file.
3. Takes the output BMP file name.
4. Validates the input files.
5. Opens the required files in binary mode.
6. Checks whether the image has enough capacity.
7. Copies the 54-byte BMP header.
8. Encodes the magic string `#*`.
9. Encodes the secret file extension.
10. Encodes the secret file size.
11. Encodes the secret file data using LSB.
12. Copies the remaining image data.
13. Generates the encoded BMP image.

### 🔓 Decoding

The decoding process follows these steps:

1. Takes the encoded BMP image.
2. Takes the output file name.
3. Opens the required files.
4. Skips the 54-byte BMP header.
5. Reads and verifies the magic string.
6. Decodes the secret file extension size.
7. Decodes the secret file extension.
8. Decodes the secret file size.
9. Extracts the hidden secret data.
10. Creates the decoded output file.

---

## 💡 LSB Technique

LSB stands for **Least Significant Bit**.

In this project, one bit of secret data is stored in the least significant bit of an image byte.

For example:

```text
Image byte : 10110110
Secret bit :        1

After encoding:
Image byte : 10110111
```

Only the least significant bit is changed, so the visual difference in the image is minimal.

The project processes **8 image bytes to store 1 character (8 bits)** of secret data.

---

## 🔑 Magic String

The project uses:

```text
#*
```

as a magic string.

During decoding, this string is checked to verify whether the BMP image contains encoded Steganography data.

---

## 📊 Example Encoding

```text
==================================
      STEGANOGRAPHY PROJECT
==================================

1. Encode
2. Decode

Enter your choice : 1

Enter source BMP image : beautiful.bmp
Enter secret file : secret.txt
Enter output image : output.bmp
```

The encoding process checks the image capacity and stores the secret data inside `output.bmp`.

---

## 📊 Example Decoding

```text
==================================
      STEGANOGRAPHY PROJECT
==================================

1. Encode
2. Decode

Enter your choice : 2

Enter encoded BMP image : output.bmp
Enter output file name : decoded.txt
```

Example output:

```text
========== DECODING STARTED ==========

Files Opened Successfully
BMP Header Skipped Successfully
Magic String Verified
Extension Size : 4
Extension : .txt
Secret File Size : 25 Bytes
Secret Data Decoded Successfully

Decoding Completed Successfully.
```

---

## ✅ Verification

The decoded file can be compared with the original secret file:

```bash
diff secret.txt decoded.txt
```

If there is no output from the command, both files contain the same data.

---

## ▶️ Compilation

Compile all C++ source files using:

```bash
g++ main.cpp steganography.cpp encode.cpp decode.cpp
```

This generates the default executable:

```text
a.out
```

---

## ▶️ Run

Run the project using:

```bash
./a.out
```

Then select:

```text
1. Encode
2. Decode
```

---

## 🧠 C++ / OOP Concepts Used

* Classes
* Objects
* Encapsulation
* Constructors
* Private and Public members
* Member functions
* Modular programming
* File stream classes
* `std::string`
* `std::ifstream`
* `std::ofstream`

Main classes used:

```text
Steganography
Encode
Decode
```

---

## 📚 Learning Outcomes

Through this project, I gained practical understanding of:

* Converting a C project into C++
* Object-Oriented Programming
* Classes and objects
* Binary file handling
* BMP image structure
* LSB based steganography
* File encoding and decoding
* Modular code organization
* Debugging and testing in C++

---

## 🚀 Future Improvements

* Support for more image formats
* Better capacity calculation based on image pixel data
* Support for larger secret files
* Improved error handling
* Password-based data protection
* GUI based interface

---

## 👨‍💻 Author

**Swaraj Gulhane**

Electronics & Telecommunication Engineering

GitHub:
https://github.com/swarajgulhane2005-rgb
