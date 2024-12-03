
# Part 1: Setup of Google Firestore Database and Structure of Stored Data

In our app, we are using Google Firestore as the database to store image metadata along with Vision API results. Firestore is a NoSQL document-based database that allows flexible and scalable data storage.


## Firestore Collection: `imageMetadata`

* **Document ID**: Each image has a unique document ID (id), which is used as the Firestore document ID to store metadata.
* **Fields Stored in Firestore**:

* `created_time`: Timestamp when the image metadata was created (string).
* `facebookImageUrl`: The URL of the image on Facebook (string).
* `gotVisionApiResults`: Boolean flag indicating if Vision API results have been fetched for the image (boolean).
* `height`: Height of the image (number).
* `id`: Unique identifier for the image (string).
* `imageLables`: An array of labels returned from the Vision API (array).
* `imageUrl`: The URL of the image in Firebase Storage (string).
* `index`: The order or index of the image (number).
* `link`: A direct link to the image (string).
* `textAnnotations`: An array of text annotations detected in the image (array).
* `userId`: The user ID associated with the image (string).
* `visionApiResults`: A map containing the complete Vision API results, including details like labelAnnotations, textAnnotations, faceAnnotations, and more (map).


### Example of stored document

<img width="688" alt="Screenshot 2024-12-02 at 8 54 08 PM" src="https://github.com/user-attachments/assets/a4f745a4-89f8-4e65-a759-4e0f4cd49619">

<img width="1297" alt="Screenshot 2024-12-02 at 8 55 03 PM" src="https://github.com/user-attachments/assets/669af87b-75fa-4610-83d2-b341ea75b285">
<img width="1333" alt="Screenshot 2024-12-02 at 8 55 16 PM" src="https://github.com/user-attachments/assets/3f25cf1b-82da-47e6-b523-b5be89b74290">
<img width="1285" alt="Screenshot 2024-12-02 at 8 55 26 PM" src="https://github.com/user-attachments/assets/0af716d0-4bf6-4b9c-88c8-c1c4cca3d3c4">


# Part 2: Adding, Updating, and Removing Data

## Adding Data:

In your app, data is added when Vision API results are fetched and stored in Firestore. This happens when the getAndSaveVisionApiResults function is executed.

* ** Querying Image Metadata**: The function first retrieves metadata of all images, processes each one, and then sends requests to the Vision API to fetch labels, text annotations, etc.

* **Saving Results in Firestore**: After the Vision API results are retrieved, the data is stored in Firestore by using the setDoc function. This function saves or updates the document with the fetched Vision API results, labels, and other metadata. The merge: true option ensures that only the new data is merged with the existing document, without overwriting the entire document.


`await setDoc(userRef, {

  ...data,
  visionApiResults: visionApiResults,
  gotVisionApiResults: true,
  imageLables: imageLables,
  textAnnotations: textAnnotations,

}, { merge: true });
`