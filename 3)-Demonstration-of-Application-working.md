## Results
### Tony
#### Successful Plant Diagnosis
<img width="100%" alt="Results 3" src="https://github.com/user-attachments/assets/e30343a8-682f-4dfc-8c16-ea7a59e92cd7" />
<img width="100%" alt="Results 1" src="https://github.com/user-attachments/assets/4f38c165-fa93-4bea-ae7b-3bcff7f23f90" />

#### Community Feed with New Plant
<img width="100%" alt="Results 2" src="https://github.com/user-attachments/assets/96181739-b6a5-4e00-ba76-6578dfeff0e7" />

### Rey
#### Successful Plant Diagnosis
<img width="100%" alt="Results Rey1" src="https://github.com/user-attachments/assets/32a40705-016e-4117-a967-f1ff1442e3f1" />

## Adding Image to Google Photos
<img width="100%" alt="Google Photos 1" src="https://github.com/user-attachments/assets/68d4926e-2292-40a3-9c5e-08f510e0ed07" />
<img width="100%" alt="Google Photos 2" src="https://github.com/user-attachments/assets/f76fa90f-6227-486f-81de-71a3f5cc0010" />

<img width="100%" alt="Google Photos 3" src="https://github.com/user-attachments/assets/630f96f4-d5c5-4f31-bf13-a887d78a4b80" />

## Gathering Audio
<img width="100%" alt="Audio 1" src="https://github.com/user-attachments/assets/dc32c01a-55fe-45d3-b18a-e1dec68e5a78" />
<img width="100%" alt="Audio 2" src="https://github.com/user-attachments/assets/f2197df5-08a8-4306-9e8a-29d4746ee5b7" />

<img width="100%" alt="Audio 3" src="https://github.com/user-attachments/assets/ebff1eca-6902-40ae-bb34-2906d9600670" />


## Data in Google Firestore
<img width="100%" alt="Data 1" src="https://github.com/user-attachments/assets/c2b5da0d-a97a-46fd-babb-ca78e6d2338a" />

<img width="100%" alt="Data 2" src="https://github.com/user-attachments/assets/c382e639-8b74-4e15-93f8-6ee7d847c36c" />

<img width="100%" alt="Data 3" src="https://github.com/user-attachments/assets/349966a4-c8d8-402a-baf9-6fe17d0afb73" />

## Gemini API
### Audio/Photos + Calls
The following are screenshots of how we build our payload that we give to Gemini. Beforehand, the audio and photos are downloaded from URLs and saved in runtime as raw bytes.

#### Instructions
<img width="100%" alt="Payload 1" src="https://github.com/user-attachments/assets/839c7eee-e53e-4306-a998-cefef5b830ad" />

#### Past Plant History
<img width="100%" alt="Payload 2" src="https://github.com/user-attachments/assets/2eaa0ea3-ad95-4c88-aa13-64d4121e6eef" />

#### New Data
<img width="100%" alt="Payload 3" src="https://github.com/user-attachments/assets/b367bc0d-653c-4213-aea6-3c2b2313f466" />

#### Sending the Payload
generateWithRetry just calls genAI.models.generateContent(payload) several times just in case Gemini API returns an error saying it is too busy right now.
<img width="100%" alt="Payload 4" src="https://github.com/user-attachments/assets/ec13f9c2-b42c-4a51-8a5b-de307d3c8844" />

### Example Gemini Results (in Firestore)
<img width="100%" alt="Gemini Results" src="https://github.com/user-attachments/assets/f086cd79-d2eb-49a2-aca8-4502d312eee6" />
<img width="100%" alt="Gemini Results 2" src="https://github.com/user-attachments/assets/b17e9f4f-5fa2-4790-8c17-9f8a2b555aa4" />
