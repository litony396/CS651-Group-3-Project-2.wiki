## Commit History
There are 80+ commits so can't fit all the commits in one screenshot, but you can check the commits here: https://github.com/litony396/CS651-Group-3-Project-2/commits/main/. This screenshot has the latest ~20 commits. 

<img width="938" height="1079" alt="commits" src="https://github.com/user-attachments/assets/d991ef3a-a401-4c69-9bf0-805c322c0223" />

## Issue Board Over Time
<img width="100%" alt="Issues #1" src="https://github.com/user-attachments/assets/a4cba3af-e622-446d-975d-c9c1b958589e" />
<img width="100%" alt="Issues #2" src="https://github.com/user-attachments/assets/d264ddce-1fc2-4a95-a317-a9ad385c8ae9" />
<img width="100%" alt="Issues #3" src="https://github.com/user-attachments/assets/a9cb4199-fcb0-4e62-ad41-7767f895eb8b" />
<img width="100%" alt="Issues #4" src="https://github.com/user-attachments/assets/625115b7-8a9c-4577-b4d9-9c4ce0269725" />
<img width="100%" alt="Issues #5" src="https://github.com/user-attachments/assets/6c442392-9443-432e-be1d-af763aee09b1" />

# Code Files
## backend/

### server.js
Listens on the port we get requests from and serves appropriate routes depending on requests (backend routes or serving React frontend)

### firebase.js
Initializes the admin Firebase SDK which the backend uses to make queries and add data to our database and storage bucket.

### analytics.js
Initializes GA4 for tracking backend calls.

## backend/routes/
### diagnoseRoutes.js
Takes calls to POST /api/diagnose and receives image data, audio data, a userID, and a plantID (optional). It makes calls to store the files into the bucket configured for this project to get URLs, generates a plantID if it was not input, gets the plant's history if it exists, and then sends it to our Gemini call function.

### plantsRoutes.js
Takes various calls which just do basic data fetch for the frontend. GET /api/plants/community gets the records needed to fill the community feed screen. GET /api/plants/:userID gets a list of all the plantIDs associated with the given userID. GET /api/plants/:userID/history?PlantID gets the records for that queried PlantID's history.

## backend/services/
### databaseService.js
Handles all the queries and writes to our Firestore database. It has functions to generate a unique plantID, get the nextDiagnosisNumber for a plant by looking for the highest diagnosis number in the database and adding to it, get all the plant records to access their id and names, get all the records that should be shown in the community feed, get the plant history of a given plant from a user, and save a new diagnosis record.

### geminiService.js
Handles our Gemini API call. Our function receives imageURLs, audioURLs, and past history of the plant. It downloads the images and audio from the URLs. It then builds a payload to send to Gemini which serves as the prompt. This payload has the instructions Gemini should follow, all the old diagnosis text from previous diagnoses of this plant, the audio and images of the immediate last diagnosis, and the new image and audio data. We chose to not send all of the images and audio because sending too much information to Gemini might make it not focus on the diagnosis of the immediate condition. Sending just the previous diagnosis would make sense since it can directly compare the very last given state to the current state. This is passed to Gemini Flash 3.0 and we make an output JSON schema for Gemini to output into.

### storageService.js
Handles upload to the Firestore storage bucket we use for uploaded images and audio. It creates a unique file name and routes audio and video into two different folders. Within these folders the userid has folders for each user's content of that type. These files are made public so that Gemini can have access to them later.

## frontend/src/
### App.jsx and App.css
Performs very simple routing to properly serve the login page, the main dashboard, and the community feed page.

### firebase.js
Initializes Firebase authentication for login using Firebase config. This adds the scope to access the Google Photos picker API.

## frontend/src/pages
### login.jsx and login.css
Renders login page and uses Firebase authentication to facilitate login to the site. The credentials from this are sent back to App.jsx to use in the future.

### dashboard.jsx and dashboard.css
Renders main page for uploading data (name, images, audio) for diagnosis and renders the diagnosis. Can also select past plants in order to render their timeline and add additional data for another diagnosis for that plant. Is the file that calls a POST request to send data to Gemini.

### communityFeed.jsx and communityFeed.css
Renders the community field which consists of recent diagnosis entries across all the users of the site. You can click on an entry in order to render the full history of that plant.

## frontend/src/components
### imageSelector.jsx and imageSelector.css
Creates all the logic of the image selection on the dashboard and renders the selector. It handles local upload but asks googlePhotosPicker.jsx to handle the Google Photos upload. 

### audioRecorder.jsx and audioRecorder.css
Creates all the logic of the audio recording (creating a local URL for the recording) on the dashboard and renders the recording. 

### googlePhotosPicker.jsx
Calls the Google Photos picker API to create a popup that allows the user to select photos from their Google Photos account. This uses a token given during authentication that gives us permissions to use this API.


