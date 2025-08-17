
# License Plate Recognition System


**This is a college project developed by Vishal.**

## About This Project

This License Plate Recognition System is a web-based application that allows users to upload vehicle images, automatically detects and recognizes license plate numbers, and stores the results in a MongoDB database. The project features a Home page, an Upload page for processing images, and a Search page to look up previously recognized license plates. The user interface is built with HTML, CSS, and Bootstrap for a modern look and feel.

This repository contains the implementation of a license plate recognition system using PyTesseract, OpenCV, and Flask for backend development. The frontend is developed using HTML and CSS.

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributing](#contributing)

## Introduction

The License Plate Recognition System aims to automatically detect and recognize license plate numbers from images. It leverages optical character recognition (OCR) to process images and extract relevant information, making it suitable for applications such as automated parking systems and security.


## Features

- **Home Page**: Welcome page with navigation to all main features.
- **Upload Page**: Upload vehicle images, process them, and view detected license plate numbers and processed images.
- **Search Page**: Search for previously recognized license plates and view their details (number, entry time, pole number, and image).
- **Automatic License Plate Detection**: Identify and extract license plates from input images using OpenCV.
- **Optical Character Recognition**: Use PyTesseract for extracting text from the detected license plates.
- **MongoDB Integration**: Store and retrieve license plate data efficiently.
- **User-Friendly Interface**: Modern, responsive web interface using HTML, CSS, and Bootstrap.

![L P N R S-Work-ezgif com-optimize](https://github.com/user-attachments/assets/15a404d3-a9d8-49cc-8674-724c4cfcaf61)

## Technologies Used

- **Backend**: Flask, PyTesseract, OpenCV
- **Frontend**: HTML, CSS
- **Other Tools**: Python, NumPy

## Installation

1. **Clone the repository:**
   ```
   git clone https://github.com/Adeen317/License-Plate-Recognition-System.git
   cd license-plate-recognition
   ```

2. **Set up a virtual environment:**
   ```
   python -m venv venv
   # On Windows use `venv\Scripts\activate`
   ```

3. **Install the dependencies:**
   ```
   pip install -r requirements.txt
   ```

4. **Install Tesseract OCR:**
   - **Windows**: Download and install from [here](https://github.com/UB-Mannheim/tesseract/wiki)
   - **macOS**: Install via Homebrew:
     ```bash
     brew install tesseract
     ```
   - **Linux**: Install via package manager:
     ```bash
     sudo apt-get install tesseract-ocr
     ```

## Usage

1. **Start the Flask application:**
   ```
   flask run
   ```

2. **Open your web browser and go to:**
   ```
   http://localhost:5000
   ```



## Project Structure

```
License-Plate-Recognition-System/
│
├── app.py                  # Main Flask application (routes: home, upload, search)
├── static/                 # Static files (CSS, images, uploads)
│   └── uploads/            # Uploaded and processed vehicle images
├── templates/              # HTML templates (index.html, upload.html, search.html)
├── requirements.txt        # List of dependencies
└── readme.md               # Project documentation
```


## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bugfix.
3. Commit your changes.
4. Push to your fork and submit a pull request.

---

**Note:** This project was created as part of a college assignment by Vishal. The Home and Search pages were added to enhance usability and data retrieval.