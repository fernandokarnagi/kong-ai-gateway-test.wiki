# New Gateway

In AI Gateway page, click the "New AI Gateway" button.

<img width="891" height="270" alt="image" src="https://github.com/user-attachments/assets/4862efda-ca1e-4713-8557-b97017600b58" />

Create new 
<img width="872" height="383" alt="image" src="https://github.com/user-attachments/assets/74af66b7-2dc9-4b0b-b9f9-2517c640b00b" />

Select Self-managed docker
<img width="554" height="439" alt="image" src="https://github.com/user-attachments/assets/b0ad54f0-5750-49da-bef1-408ce035ced1" />
# AI Dataplane is running

<img width="1011" height="282" alt="image" src="https://github.com/user-attachments/assets/ae11a610-3201-43bb-9db3-3d85d45ad9d4" />


***


# Add new provider
<img width="1554" height="668" alt="image" src="https://github.com/user-attachments/assets/4a89b374-3149-4205-b7f7-a7bf6ff807b4" />

***

# Add model
<img width="1084" height="474" alt="image" src="https://github.com/user-attachments/assets/89032285-a526-4e9a-9eec-cd811d5d7179" />
<img width="1538" height="613" alt="image" src="https://github.com/user-attachments/assets/0ce283b0-0082-4380-a25c-2d3b9523a655" />
<img width="1087" height="174" alt="image" src="https://github.com/user-attachments/assets/0643fc2f-3042-4611-84cb-173f8f188e44" />

***

Testing with apikey

```
curl -X POST --insecure "https://localhost:8443/openai/managed/chat/completions" \
     --no-progress-meter --fail-with-body  \
     -H "Accept: application/json" \
     -H "Content-Type: application/json" \
     --json '{
       "messages": [
         {
           "role": "user",
           "content": "Say this is a test!"
         }
       ],
       "model": "gpt-5.4-nano"
     }'
     
```

Received response
```
{
  "id": "chatcmpl-EKCFvrZVtnedb5kibjg7e9nUZZvND",
  "object": "chat.completion",
  "created": 1788482379,
  "model": "gpt-5.4-nano-2026-03-17",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Say this is a test!",
        "refusal": null,
        "annotations": []
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 12,
    "completion_tokens": 9,
    "total_tokens": 21,
    "prompt_tokens_details": {
      "cached_tokens": 0,
      "audio_tokens": 0
    },
    "completion_tokens_details": {
      "reasoning_tokens": 0,
      "audio_tokens": 0,
      "accepted_prediction_tokens": 0,
      "rejected_prediction_tokens": 0
    }
  },
  "service_tier": "default",
  "system_fingerprint": null
}
```

***

# Create Auth strategy

<img width="1523" height="1168" alt="image" src="https://github.com/user-attachments/assets/312df6f5-2766-47e0-8319-8dfa6a02c373" />

***

# Create new consumer with key

<img width="937" height="658" alt="image" src="https://github.com/user-attachments/assets/58a14686-0278-4d5c-bc48-901629929b32" />

<img width="893" height="410" alt="image" src="https://github.com/user-attachments/assets/2f961736-80d3-4c78-92a4-95870abdec35" />

# Add into consumer group

<img width="830" height="560" alt="image" src="https://github.com/user-attachments/assets/a61baa98-aaf4-4668-9c45-32743f122f0b" />

***

# Enable access to the model

<img width="1015" height="541" alt="image" src="https://github.com/user-attachments/assets/63b96bb0-a547-423d-961b-ee0b28f45629" />

***

# Make sure dataplane in sync

<img width="1015" height="336" alt="image" src="https://github.com/user-attachments/assets/525f1be5-6628-4d6a-a6dd-8914e79ccd69" />

***

# Test with apikey header

```
curl -X POST --insecure "https://localhost:8443/openai/managed/chat/completions" \
     --no-progress-meter --fail-with-body  \
     -H "Accept: application/json" \
          -H "apikey: 12345" \
     -H "Content-Type: application/json" \
     --json '{
       "messages": [
         {
           "role": "user",
           "content": "Say this is a test!"
         }
       ],
       "model": "gpt-5.4-nano"
     }'
     
```

Error output

```
{
  "message":"You cannot consume this service",
  "request_id":"55d32c547e7025189d5ab030905bf27e"
curl: (22) The requested URL returned error: 403
}

```

# Test with apikey query string

```
curl -X POST --insecure "https://localhost:8443/openai/managed/chat/completions?apikey=12345" \
     --no-progress-meter --fail-with-body  \
     -H "Accept: application/json" \
     -H "Content-Type: application/json" \
     --json '{
       "messages": [
         {
           "role": "user",
           "content": "Say this is a test!"
         }
       ],
       "model": "gpt-5.4-nano"
     }'
     
```

Same error

```
{
  "message":"You cannot consume this service",
  "request_id":"3ca5605cea417b77a8607e52a32aed12"
curl: (22) The requested URL returned error: 403
}
```

***

# Testing with no ACL, just apikey, received 401 error

```
curl -X POST --insecure "https://localhost:8443/openai/managed/chat/completions?apikey=12345" \
     --no-progress-meter --fail-with-body  \
     -H "Accept: application/json" \
     -H "Content-Type: application/json" \
     --json '{
       "messages": [
         {
           "role": "user",
           "content": "Say this is a test!"
         }
       ],
       "model": "gpt-5.4-nano"
     }'

curl: (22) The requested URL returned error: 401
{"message":"Unauthorized"}%

```






