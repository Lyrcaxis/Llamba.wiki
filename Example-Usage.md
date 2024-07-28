# Example Usage
###### (see [BatchingTest](https://github.com/Lyrcaxis/Llamba/blob/main/Tests/BatchingTest.cs) for in-project usage)

### curl:
```bash
curl -X POST http://127.0.0.1:5059/chat/completion -H "Content-Type: application/json" -d '{"messages":[{"content":"Hello AI","role":"user"}],"stream":false}'
```

### C#:
```cs
record LocalResponse(string content, string delta, string finish_reason);

public static async Task<string> Message_Request(string userMessage) {
    var messages = new ChatMessage[] { new ChatMessage("user", userMessage) };
    var query = new LocalChatQuery() { messages = messages, stream = false };
    var message = new HttpRequestMessage(HttpMethod.Post, "http://127.0.0.1:5059/chat/completion") { Content = JsonContent.Create(query) };
    using var httpResponse = await new HttpClient().SendAsync(message, HttpCompletionOption.ResponseHeadersRead);
    return await httpResponse.Content.ReadAsStringAsync();
}

public static async Task Stream_Request(string userMessage, System.Action<string> OnTokenReceived) {
    var messages = new ChatMessage[] { new ChatMessage("user", userMessage) };
    var query = new LocalChatQuery() { messages = messages, stream = true };
    var message = new HttpRequestMessage(HttpMethod.Post, "http://127.0.0.1:5059/chat/completion") { Content = JsonContent.Create(query) };
    using var httpResponse = await new HttpClient().SendAsync(message, HttpCompletionOption.ResponseHeadersRead);
    using var sr = new StreamReader(await httpResponse.Content.ReadAsStreamAsync());

    while (!sr.EndOfStream) {
        while (sr.Peek() == -1) { await Task.Delay(5); }
        var line = "";
        await Task.Run(async () => line = await sr.ReadLineAsync());

        if (string.IsNullOrWhiteSpace(line)) { await Task.Delay(1); continue; }
        var newLine = line.StartsWith("data: ") ? line["data: ".Length..] : line;
        var newResponse = JsonSerializer.Deserialize<LocalResponse>(newLine);
        OnTokenReceived.Invoke(newResponse.delta);
    }
}
```

### javascript:
- [batching](https://github.com/Lyrcaxis/Llamba/blob/main/wwwroot/js/batch.js#L26)
- [streaming](https://github.com/Lyrcaxis/Llamba/blob/main/wwwroot/js/chat.js#L129)
