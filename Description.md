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

<img width="676" alt="Screenshot 2024-12-02 at 7 20 34 PM" src="https://github.com/user-attachments/assets/46eb98b7-4b1e-4cc2-8321-4f591262296c">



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

Given the Vision API metadata, GPT would generate a witty message like this:

<img width="683" alt="Screenshot 2024-12-02 at 7 24 09 PM" src="https://github.com/user-attachments/assets/3e7bdff9-9e69-4732-8f43-0f44bd0ac6bd">

**Output Message**: "Looks like the sun isn't the only thing shining today! Your friends bring the warmth and the laughs. Cheers to making memories that sparkle brighter than the beach waves!"



# File: SpeechToText.js

## Purpose:

This React component records audio using the user's microphone and converts it to text using the Google Speech-to-Text API.

## Key Features:

* **Recording**: Initiates and stops audio recording using MediaRecorder.
* **Audio Conversion**: Converts the recorded audio to base64 format.
* **API Integration**: Sends the audio to Google Speech-to-Text API for transcription.
* **State Management**: Handles states for recording status and transcription text.
* **UI**: Displays a dynamic UI (microphone icon and ripple effect) based on recording status.

## Usage:

The component receives a setText callback prop to pass the transcribed text back to the parent component.

## Cleanup:

Releases resources when the component is unmounted.


# File: Dashboard.jsx

## Key Features of the Dashboard Component:

### State Management:

* `loading`: Tracks the loading state of the page.
* `imageMetadata`: Holds metadata for images fetched from Firestore.
* `lablesPerLine`: Organizes labels for display.
* `fetchingData`: Tracks data fetching status.
* `wittyText`: Stores the result from AI-generated text.
* `wittyTextLoader`: Tracks loading of witty text.
* `searchResults`: Stores results from image filtering based on labels.

## Functions for Image and Data Handling:

* `getSelectedLables()`: Filters images based on provided labels.
* `getDataFromPrompt()`: Fetches AI-generated content (e.g., witty text) from Google's Gemini API.
* `getMeAllMatchingLables()`: Filters and returns images based on a search query by finding matching labels.
* `getImageMetadata()`: Fetches image metadata from Firestore and organizes labels into lines for display.
* `handleLogout()`: Logs out the user and disconnects from Facebook.
* `uploadImage()`: Uploads images to Firebase Storage and returns the download URL.
* `storeImagesToFirestore()`: Stores image metadata in Firestore after checking if the image already exists.
* `processFacebookImage()`: Processes Facebook images, uploads them to Firebase, and stores metadata in Firestore.
* `fetchFaceBookData()`: Fetches data from Facebook, handles login, and processes Facebook images.
* `getAndSaveVisionApiResults()`: Processes and analyzes images using the Google Vision API.
