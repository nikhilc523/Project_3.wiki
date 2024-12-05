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

## Tech Stack

* **Frontend**: HTML, CSS, Javascript, React.js
* **Backend**: Node.js
* **Database**: Google Firestore
* **API's**: Google Gemini API, OpenAI API, Google Vision API, Google Cloud Speech-to-Text API
* **Deployment**: Google Cloud App Engine


## Signup Page

Simplify your signup process by logging in with your Facebook credentials. No need to create a separate account—just a few clicks, and you're ready to access all our features seamlessly.

<img width="1440" alt="Screenshot 2024-12-04 at 1 28 27 PM" src="https://github.com/user-attachments/assets/02353551-c3dd-43fb-b8af-5fb9a276bc8f">

## Dashboard

Your dashboard showcases all the photos you've posted on your Facebook profile. We retrieve these images and display them in an organized layout, tailored to the frame size. Additionally, you’ll notice scrolling labels generated using the Google Vision API, providing insightful tags for your photos.

<img width="1440" alt="Screenshot 2024-12-04 at 1 28 45 PM" src="https://github.com/user-attachments/assets/71f14d93-aa39-46c9-8980-71307dcf6ab6">

<img width="1439" alt="Screenshot 2024-12-04 at 1 29 02 PM" src="https://github.com/user-attachments/assets/c2f185d0-3a71-4468-b2c3-1d61d4e4de5c">

## Filter photos

With hundreds of photos from your Facebook profile, you can easily filter them based on tags. For example, if you want to view only the photos where you're playing billiards, simply apply the relevant tag, and we'll display just those moments. You can remove the filter anytime to return to your full dashboard and explore all your photos as usual.

<img width="1438" alt="Screenshot 2024-12-04 at 1 29 44 PM" src="https://github.com/user-attachments/assets/4588e46d-f77e-46a7-b09b-c8f6b4a8f0c6">

## Search Functionality

Easily find specific photos with our powerful search feature. Simply type a phrase like "**Me playing a guitar**," and our system takes care of the rest. Your search query is processed using the Google Gemini API for advanced NLP, which identifies relevant labels from the database. Based on these labels, we retrieve and display the exact photos you’re looking for, making your photo exploration seamless and intuitive.

<img width="1440" alt="Screenshot 2024-12-04 at 1 30 07 PM" src="https://github.com/user-attachments/assets/13808b83-6ccb-4c22-ac3c-d054a06a2dca">

<img width="1440" alt="Screenshot 2024-12-04 at 1 30 23 PM" src="https://github.com/user-attachments/assets/bb85f7f5-d4df-4217-bbee-a0ee54d4aa9d">

## Voice Search

Find your photos effortlessly using voice commands! Instead of typing, simply speak phrases like "Me with a red racing car," and let the system do the rest. 

 
<img width="1440" alt="Screenshot 2024-12-04 at 1 31 23 PM" src="https://github.com/user-attachments/assets/29e06cd5-3d56-4a4a-9502-6d9f4d77ba57">



With just a few words, you’ll see your amazing photo with the racing car displayed instantly. It's fast, fun, and hands-free!



<img width="1440" alt="Screenshot 2024-12-04 at 1 32 19 PM" src="https://github.com/user-attachments/assets/807ef891-09fa-437d-a863-047cef284f1d">


## Witty Text Generation

Turn your photos into a fun experience! Using the extracted text labels from each image, we leverage the power of the OpenAI API to generate clever and witty captions. Let your photos tell a story with humor and creativity, all crafted just for you.

<img width="1434" alt="Screenshot 2024-12-04 at 1 32 39 PM" src="https://github.com/user-attachments/assets/9a465f8c-a06a-46d0-84d2-204306d3e64a">

<img width="1440" alt="Screenshot 2024-12-04 at 1 32 54 PM" src="https://github.com/user-attachments/assets/ac0c1ddf-5fb9-4f75-b4a6-e82799161c94">




