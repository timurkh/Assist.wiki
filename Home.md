# Howto launch the application

* create static/firebase.js with firebase project credentials:

`var firebaseConfig = {  
            apiKey: "...",  
            authDomain: "tactical-assist.firebaseapp.com",  
            projectId: "tactical-assist",  
            storageBucket: "tactical-assist.appspot.com",  
            messagingSenderId: "774377271176",  
            appId: "1:774377271176:web:57861aa0a873625e49d43d",  
            measurementId: "G-90523TLNG1"  
          };`
* if app is going to be hosted in GAE, just upload it 
`#gcloud app deploy
* if app is going to run locally, define env variable GOOGLE_APPLICATION_CREDENTIALS and point it to file with firestore creds (can be obtained in firebase console)

`#cat /home/timur/auth/assist.json  
{  
  "type": "service_account",  
  "project_id": "tactical-assist",  
  "private_key_id": "...",  
  "private_key": "-----BEGIN PRIVATE KEY----- 
 \nMIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQDWVUAgVAwBsuI5\nCxBMI4bFQYuTmgkAC28tWfgQOzX7ePUHH6Ku038pyl+EtUms8pEgdWc8Ro1fa3Md\npqFgFVba9EBFZ0IG5dpnnzXBPdYl6OOIOXpQPIYvL94JSq44ueshRuB3aqJtqjEM\ngYKhBXkflrOdkL86mHTux+vTnbNJgUkQmF87CFh28oYUhyWEkubhkXFGYr641UaY\nK7PHxt6PlKXgMXGpDFbG0ih6mlsd2jQvDL/TnVSkN/QaZMinIbNM/gMC1eUZB4I1\np13AOfkaJ+Y1qpNM/dNo1QrlhqcxYEApp8aFtLqM0c4qqR9cMbgYsCcKmzy0jAS0\nBP+JFyt3AgMBAAECggEAVXyoOJy9MzpBn8...\n-----END PRIVATE KEY-----\n",  
  "client_email": "firebase-adminsdk-c@tactical-assist.iam.gserviceaccount.com",  
  "client_id": "11034949785",  
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",  
  "token_uri": "https://oauth2.googleapis.com/token",  
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",  
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-c%40tactical-assist.iam.gserviceaccount.com"  
}  
`

After first launch, there would be certain amount of errors because of missing firestore indexes. Simply follow instructions provided by the error messages and create them.

# Launching tests
* Data model tests

`go test assist/db  -v -count 1 -cover`
* HTTP methods performance tests

`go test assist -bench=. -v`