# Image Steganography Using LSB Technique

## Project Overview

Image Steganography is a C-based application that hides secret information inside a BMP image using the Least Significant Bit (LSB) technique.

The hidden information can later be extracted from the stego image through a decoding operation.

This project demonstrates file handling, bitwise operations, data encoding, and data decoding using C programming.

## Features

- Encode secret data into a BMP image
- Decode hidden data from a stego image
- Implements the Least Significant Bit (LSB) technique
- Supports hiding text files inside BMP images
- Preserves the visual appearance of the original image
- Validates image capacity before encoding
- Stores metadata required to retrieve hidden files
- Uses binary file handling and bitwise operations

## How It Works

The project provides two main operations:

### 1. Encoding

During encoding, secret information is embedded into the source BMP image.

The encoding process stores:

1. BMP header
2. Magic string
3. Secret file extension size
4. Secret file extension
5. Secret file size
6. Secret file data
7. Remaining image data

Each bit of the secret information is stored in the Least Significant Bit (LSB) of the image data bytes.

### 2. Decoding

During decoding, the application reads the LSBs of the stego image and reconstructs the hidden information.

The decoding process retrieves:

1. Magic string
2. Secret file extension size
3. Secret file extension
4. Secret file size
5. Secret file data

The extracted information is written into a new output file.

## Technologies and Concepts Used

- C Programming
- File Handling
- Binary File Operations
- Bitwise Operators
- Structures
- Pointers
- Command-Line Arguments
- BMP Image Processing
- Encoding and Decoding

## Project Structure

```text
Image-Steganography/
│
├── encode.c
├── encode.h
├── decode.c
├── decode.h
├── common.h
├── types.h
├── main.c
├── Makefile
├── beautiful.bmp
└── secret.txt
```

## Compilation

Using GCC:

```bash
gcc *.c -o steganography
```

Or using Makefile:

```bash
make
```

## Usage

### Encoding

```bash
./steganography -e beautiful.bmp secret.txt stego.bmp
```

This hides the contents of `secret.txt` inside `beautiful.bmp` and creates `stego.bmp`.

### Decoding

```bash
./steganography -d stego.bmp decoded
```

This extracts the hidden information from `stego.bmp`.

## Understanding the LSB Technique

The Least Significant Bit is the rightmost bit of a byte.

**Example:**

Original image byte:

```text
10110110
```

Secret bit:

```text
1
```

After encoding:

```text
10110111
```

Only the least significant bit is modified. This creates a very small change in the pixel value, which is generally not noticeable visually.

## Learning Outcomes

Through this project, I gained practical experience with:

- File handling in C
- Bitwise operators
- Manipulating individual bits
- Understanding BMP image structure
- Encoding and decoding techniques
- Pointers and structures
- Modular programming
- Error handling and input validation

## Applications

- Concealing information inside digital media
- Digital watermarking concepts
- Information hiding
- Understanding data encoding techniques

## Author

**Vishal**
