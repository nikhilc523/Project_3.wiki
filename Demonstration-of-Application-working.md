
## Each user results/ contributions

<img width="1439" alt="Screenshot 2024-12-03 at 2 51 10 AM" src="https://github.com/user-attachments/assets/83fccea7-afa1-44ea-b185-2a2af9e053fe">
<img width="1435" alt="Screenshot 2024-12-03 at 2 50 54 AM" src="https://github.com/user-attachments/assets/553d3f48-5fa2-4319-a3af-6d23227d2d6a">




## Change in output after adding a new photo to the facebook account


<img width="1050" alt="Screenshot 2024-12-03 at 2 41 15 AM" src="https://github.com/user-attachments/assets/13b415c5-4421-497c-9519-a38a11b1bff4">
<img width="1053" alt="Screenshot 2024-12-03 at 2 41 01 AM" src="https://github.com/user-attachments/assets/f38a18dc-3996-4ae5-b66b-1c290790d33c">




## Google Database storage

<img width="1437" alt="Screenshot 2024-12-02 at 2 23 22 PM" src="https://github.com/user-attachments/assets/8ddd7fbe-6f46-4ed5-8c93-615635d1a3c1">
<img width="1435" alt="Screenshot 2024-12-02 at 2 23 58 PM" src="https://github.com/user-attachments/assets/911c59bf-2a7e-48fb-8b2b-dd915b54b611">


### Usage of VisionAPI

## Key Steps:

### Initialization: 

The `getAndSaveVisionApiResults` function begins by logging the start of the Vision API process and calling another function (getImageMetadata) to retrieve image metadata. After that, it checks for the API key from environment variables and retrieves metadata for images, which will be used for the Vision API calls.

### Iterating Over Image Metadata:

* The `imageMetadata.forEach(async (data)` loop processes each item in the `imageMetadata` array. This metadata includes an id, imageUrl, and userId, which are used in the API request.

* The loop checks if the `gotVisionApiResults` field is already set to true. If it is, that means the Vision API results for this image already exist in Firestore, and no further API call is made. If not, the code proceeds to call the Vision API.

### Making the Vision API Call:

<img width="1035" alt="Screenshot 2024-12-02 at 8 29 16 PM" src="https://github.com/user-attachments/assets/97dffb3d-fdaf-4882-b697-ed19d68e7b92">



**API Key:** The apiKey is retrieved from the environment variable `REACT_APP_GOOGLE_VISION_API_KEY`. This key is used for authentication when calling the Google Vision API.

**Axios Request:**

The axios.post method is used to send a POST request to the Google Vision API endpoint:

[https://vision.googleapis.com/v1/images:annotate?key=${apiKey}](https://vision.googleapis.com/v1/images:annotate?key=${apiKey})

The request payload (data being sent in the axios.post) contains the image URL (imageUrl) and specifies the features to be analyzed by the Vision API, including:

* `LABEL_DETECTION: Detects labels or objects in the image.`
* `TEXT_DETECTION: Detects text within the image.`
* `FACE_DETECTION: Detects faces within the image.`
* `LANDMARK_DETECTION: Detects landmarks or famous structures.`
* `LOGO_DETECTION: Detects logos in the image.`
* `SAFE_SEARCH_DETECTION: Detects potentially unsafe or inappropriate content (e.g., adult content).`
* `IMAGE_PROPERTIES: Returns image properties such as color distribution.`
* `CROP_HINTS: Suggests crop areas within the image to improve focus on important content.`

### Handling Vision API Response:

* The `response.data.responses[0]` contains the results of the Vision API, which are stored in `visionApiResults`. These results include information from all the requested features like labels, text, faces, etc.

* The results are logged for debugging purposes.

### Updating Firestore with Vision API Results:

* The imageMetadata document is updated in Firestore with the `visionApiResults` (i.e., the data received from the Vision API).
* Additional fields like `gotVisionApiResults` are set to true to indicate that the Vision API results have been fetched.
* Text and label annotations (imageLables, textAnnotations) are also extracted from the visionApiResults and stored in the Firestore document.

Processing Image Labels:

* After storing the results, the `processLables` function is called. This function queries all documents in the `imageMetadata` collection for a specific userId and processes each image’s label annotations (labelAnnotations).

* It extracts the descriptions from the label annotations (e.g., "cat", "dog", "beach") and updates each Firestore document with the processed labels.

### How the Vision API Is Used:

**Endpoint:** The Google Vision API's endpoint is https://vision.googleapis.com/v1/images:annotate?key={apiKey}, where {apiKey} is replaced with the actual API key.

**Request Payload**: The payload sent to the API contains:

* The imageUri pointing to the image URL that is being analyzed.
* A list of feature types (features) specifying what kind of analysis should be performed on the image. These include detection for labels, text, faces, etc.

**Response**: The API returns a response with the analysis results, which include:

* Detected labels, text, faces, and other features (if applicable).
* The labels can include objects, scenes, or concepts identified in the image.
* Text detected in the image is also returned in the textAnnotations field.
* Each type of result (e.g., labelAnnotations, textAnnotations) contains an array of objects with relevant information.
* Storing Results in Firestore: After fetching the results from the Vision API, the data is stored in Firestore using the setDoc function.
* The visionApiResults are stored along with additional fields such as imageLables and textAnnotations, which are derived from the API response.

### Error Handling:

* Error Handling for API Call: If an error occurs while fetching results from the Vision API, it is caught in the catch block, and an error message is logged.
* Error Handling for Firestore Update: Similarly, if there's an error while updating Firestore with the Vision API results, it is caught and logged.


## Screenshots of results returned by visionAPI

<img width="808" alt="Screenshot 2024-12-02 at 8 32 08 PM" src="https://github.com/user-attachments/assets/1106d399-b2ab-4414-9b99-d2e80c6b9758">
<img width="808" alt="Screenshot 2024-12-02 at 8 32 22 PM" src="https://github.com/user-attachments/assets/7db4e6fb-9c28-4e1a-91b8-f95083b0786f">

<img width="808" alt="Screenshot 2024-12-02 at 8 32 33 PM" src="https://github.com/user-attachments/assets/7d0e04b6-45cf-49f7-945c-a05809c91082">

<img width="818" alt="Screenshot 2024-12-02 at 8 32 45 PM" src="https://github.com/user-attachments/assets/28913c21-eff7-406e-a085-30ee7d4fc616">

<img width="1428" alt="Screenshot 2024-12-02 at 8 33 00 PM" src="https://github.com/user-attachments/assets/06ebb9ff-63e6-4485-a59b-2d5d29f09181">



