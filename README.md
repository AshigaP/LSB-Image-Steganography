# LSB Image Steganography

## About the Project
LSB (Least Significant Bit) Image Steganography is a C programming project that allows users to hide secret text messages inside BMP image files and retrieve the hidden messages whenever required.

The project uses the Least Significant Bit technique to embed secret data into image pixels without significantly changing the original image appearance.

## Project Objective
The main objective of this project is to understand image steganography and implement data hiding techniques using C programming, file handling, and bitwise operations.

## Features
- Encode secret text into a BMP image.
- Decode and retrieve hidden messages from an encoded BMP image.
- Supports secret text files as input.
- Validates input file extensions.
- Checks image capacity before encoding.
- Preserves the original image data while embedding secret information.

## Technologies Used
- C Programming
- BMP Image Processing
- File Handling
- Bitwise Operations
- Structures
- Pointers

## Concepts Implemented
- Least Significant Bit (LSB) technique
- Bit manipulation
- File operations
- Functions and structures
- Command-line arguments
- Input validation

## Encoding Process
1. Read the source BMP image.
2. Validate the input files.
3. Check whether the image has sufficient capacity.
4. Embed the secret message into the image using the LSB technique.
5. Generate a new encoded BMP image.

## Decoding Process
1. Read the encoded BMP image.
2. Extract the hidden information from the image pixels.
3. Retrieve the secret message.
4. Save the decoded message into an output file.



