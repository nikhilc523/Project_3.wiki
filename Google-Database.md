
# Part 1: Setup of Google Firestore Database and Structure of Stored Data

In your app, you are using Google Firestore as the database to store image metadata along with Vision API results. Firestore is a NoSQL document-based database that allows flexible and scalable data storage.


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