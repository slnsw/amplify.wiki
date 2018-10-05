Now `amplify` supports [VoiceBase](https://www.voicebase.com/) uploading/processing of transcripts. 

Do do so, 

- Go the the `Transcript form`
- select `Upload with VoiceBase` option
- upload your transcript file


How it works

- When a transcript file is uploaded, the actual file will be uploading to S3
- then a background job will created to call the VoiceBase api with the S3 url


- There is a seperate schedule task which runs every `x` mins to check the status 
- If the VoiceBase api shows the transcript as processed, then the file will download and updated the local DB
   