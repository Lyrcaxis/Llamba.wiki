# Example Usage
###### (see [BatchingTest](https://github.com/Lyrcaxis/Llamba/blob/main/Tests/BatchingTest.cs) for in-project usage)

### curl:
```bash
curl -X POST http://127.0.0.1:5059/chat/completion -H "Content-Type: application/json" -d '{"messages":[{"content":"Hello AI","role":"user"}], "stream":false}'

curl -X POST http://127.0.0.1:5059/batch -H "Content-Type: application/json" -d '{"chatQueries": ["messages":[{"content":"Hello AI","role":"user"}], "messages":[{"content":"Hello AI","role":"user"}]], "stream":false}'
```

### javascript:
- [batching](https://github.com/Lyrcaxis/Llamba/blob/main/wwwroot/js/batch.js#L107)
- [streaming](https://github.com/Lyrcaxis/Llamba/blob/main/wwwroot/js/chat.js#L129)
