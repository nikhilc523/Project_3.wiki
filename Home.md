## Group Members

* Nikhil Chowdary Nettem
* Kushal Reddy Reddipalli
* Akhila Vunyala



# FotoNest:

The FotoNest is designed to help users manage and search through their photos efficiently. By using  modern technologies like NLP, Google Vision API, Google Gemini API, Open AI and Google Cloud Firestore, the system automatically categorizes, processes, generate witty texts  and retrieves photos based on natural language queries, making it more user-friendly and intuitive than conventional photo management applications.

## Key Features:

### Photo Upload and Categorization:

After a user logs in via Facebook, the system automatically retrieves their uploaded photos and processes them using the Google Vision API. This API detects objects, faces, landmarks, and text within the images, generating detailed metadata for each photo.

The labels acquired from the Vision API are displayed on the screen. When the user clicks on a specific label, such as "billiards," the system filters and displays only the photos associated with that label.

### Advanced Search Functionality:

Users can perform search queries such as "photos of myself playing with guitar in a black shirt," and the system will retrieve the appropriate photos based on metadata . The system also supports speech-to-text searches, allowing users to speak their queries, which will then be processed and converted into text for search results. We used the Google Gemini API to filter photos based on the text provided.


### Witty Text Generation

Using the OpenAI API, we generate witty text based on the Vision API metadata. The process begins by calling extractImportantData to process the raw data, and then constructs a detailed GPT prompt to ensure high-quality generated messages. The system also includes user instructions to ignore non-meaningful text or data anomalies.

Example Output Message: "Looks like the sun isn't the only thing shining today! Your friends bring the warmth and the laughs. Cheers to making memories that sparkle brighter than the beach waves!"

# Tech Stack

* ### **Frontend**: HTML, CSS, Javascript, React.js
* ### **Backend**: Node.js
* ### **Database**: Google Firestore
* ### **API's**: Google Gemini API, OpenAI API, Google Vision API, Google Cloud Speech-to-Text API
* ### **Deployment**: Google Cloud App Engine
