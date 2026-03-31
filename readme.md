# Smart Document Scanner & Enhancer

## Overview
This project is a Python-based Computer Vision utility that mimics the behavior of popular mobile scanning apps. It takes an unaligned, poorly lit photograph of a document, automatically detects its corners, corrects the perspective to flatten the image, and enhances the text using adaptive thresholding.

## Why this matters?
Digitizing physical records (receipts, handwritten notes, forms) is a universal need. Standard photos suffer from perspective distortion and uneven lighting (shadows from the camera). This tool programmatically resolves both issues, creating a high-contrast, perfectly flat digital scan suitable for OCR (Optical Character Recognition) or archiving.

## Setup Instructions
1. Clone this repository: `git clone [your-repo-link]`
2. Navigate to the folder: `cd [your-repo-name]`
3. Install dependencies: `pip install -r requirements.txt`

## How to Use
1. Place a photo of a document into the project directory (ensure the document contrasts with the background surface it is resting on). Name it `test_receipt.jpg`.
2. Run the script: `python main.py`
3. Check the folder for `scanned_output.jpg` to see the flattened, black-and-white enhanced scan.