## Commit History


<img width="1399" alt="Screenshot 2024-12-02 at 1 47 35 PM" src="https://github.com/user-attachments/assets/5aa2a153-c7f3-4429-976e-f714d7d761f8">
<img width="1392" alt="Screenshot 2024-12-02 at 1 47 20 PM" src="https://github.com/user-attachments/assets/855db3ce-4231-48ad-ba51-3b811dc34864">

## Issue board


<img width="1401" alt="Screenshot 2024-12-02 at 2 05 57 PM" src="https://github.com/user-attachments/assets/acd74218-8a5a-4273-9d9a-feb77285e693">
<img width="1396" alt="Screenshot 2024-12-02 at 2 05 48 PM" src="https://github.com/user-attachments/assets/f636920e-a41b-4b10-9a49-e4c5c6e22485">





<img width="1379" alt="Screenshot 2024-11-14 at 3 57 02 PM" src="https://github.com/user-attachments/assets/cd13029e-1e08-4eaf-a4dc-b02b33ab24e7">
<img width="1400" alt="Screenshot 2024-12-02 at 1 59 35 PM" src="https://github.com/user-attachments/assets/f8ea2253-e5ad-497f-8357-a8ffdc58c6ec">
<img width="1400" alt="Screenshot 2024-12-02 at 1 59 19 PM" src="https://github.com/user-attachments/assets/6278bb21-8048-4fcf-bcd3-9b35b68a4469">
<img width="1391" alt="Screenshot 2024-12-02 at 1 58 24 PM" src="https://github.com/user-attachments/assets/d1f16626-9a5d-495d-ba55-56c41af74bcc">
<img width="1401" alt="Screenshot 2024-12-02 at 1 58 56 PM" src="https://github.com/user-attachments/assets/20b4ddf9-672b-4822-9553-79009a26882d">


# Major code file description

## File: extractImportantData.js

### Overview:

The extractImportantData.js file contains the core logic for processing raw data from the Google Cloud Vision API and converting it into a structured format. This allows downstream components to effectively use the processed data for generating insights or further actions.

### Key Functions:

**extractImportantData(apiResults)**

**Purpose:**

Extracts and formats the most relevant information from the Vision API's results into a simplified, structured object.

**Input:**

apiResults - Raw JSON object returned by Google Cloud Vision API.

**Output:**

A structured object with the following key components:

* **textAnnotations**: Text content found in the image using OCR (if available).
* **faceAnnotations**: Likelihood ratings of facial expressions (e.g., joy, sorrow, anger).
* **labelAnnotations**: Object or scene labels describing image content.
* **safeSearchAnnotation**: Content safety ratings for adult, spoof, violence, and racy content.

### Core Features:

* Handles missing or undefined fields by assigning a default value ('UNKNOWN').
* Converts lists of annotations into simplified arrays or objects for easier processing.

**Example Processed Output:**



`{`
  `"textAnnotations": ["Best day ever!", "Vacation"],`

  `"faceAnnotations": [`

    `{`

      `"joyLikelihood": "VERY_LIKELY",`

      `"sorrowLikelihood": "UNLIKELY",`

      `"angerLikelihood": "UNLIKELY",`

      `"surpriseLikelihood": "POSSIBLE",`

      `"blurredLikelihood": "UNLIKELY",`

      `"headwearLikelihood": "UNKNOWN"`

    `}`

  `],`

  `"labelAnnotations": ["beach", "sunlight", "group of people"],`

  `"safeSearchAnnotation": {`

    `"adult": "VERY_UNLIKELY",`

    `"spoof": "UNLIKELY",`

    `"medical": "UNLIKELY",`

    `"violence": "VERY_UNLIKELY",`

    `"racy": "VERY_UNLIKELY"`

  `}`

`}`


# JsonData(data)

## Purpose:

Converts the processed Vision API results into a formatted prompt string for GPT, instructing it to generate witty and human-like messages based on the metadata.

### Input:

data - Processed image metadata (Vision API results).

### Output:

A string prompt ready for input into GPT.

## Core Features:

* Calls extractImportantData to process the raw Vision API data.
* Constructs a detailed GPT prompt, including example input and output, to ensure high-quality generated messages.
* Includes user instructions to ignore non-meaningful text or data anomalies.

**Example Prompt Template:**


You are an AI trained to generate witty, emotionally relevant messages based on visual content and metadata. For the given image and its associated metadata, craft a message that reflects the human emotion conveyed in the photo...
Purpose of the File:
Data Processing: Simplifies and structures complex API responses for easier use.
GPT Integration: Provides a bridge between the Vision API's metadata and the AI model's creative capabilities, ensuring meaningful message generation.