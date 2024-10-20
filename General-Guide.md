# General Guide:

Endpoints can be reached via HTTP Requests. Each endpoint has an associated query object that it expects as body, and writes back *something* as a Response.

When marking `stream = true` in a query, the server will keep writing to the HTTP Response's body as soon as *some* info is available. Otherwise all at once on end.

Streamed responses follow this format: `$"data: {JSON.Serialize(outputObj)}\n\n"`. Check the [javascript examples](https://github.com/Lyrcaxis/Llamba/blob/main/wwwroot/js/chat.js#L141) for a way to parse JUST the response.


### Chat Endpoint `"/chat/completion":POST`
- Code: [ChatEndpoint.cs](https://github.com/Lyrcaxis/Llamba/blob/main/Server/ChatEndpoint.cs)
- Expects [ChatQuery](https://github.com/Lyrcaxis/Llamba/blob/main/Server/ChatQuery.cs) as the HTTP Request's body.
- Outputs [LocalResponse](https://github.com/Lyrcaxis/Llamba/blob/465073bfefae48a3081f07a4dff80ef6a16bf2f2/Server/ChatEndpoint.cs#L62C19-L62C32).


### Completion Endpoint `"/text-completion/completion":POST`
- Code: [CompletionEndpoint.cs](https://github.com/Lyrcaxis/Llamba/blob/main/Server/CompletionEndpoint.cs)
- Expects [CompletionQuery](https://github.com/Lyrcaxis/Llamba/blob/main/Server/CompletionQuery.cs) as the HTTP Request's body.
- Outputs [LocalResponse](https://github.com/Lyrcaxis/Llamba/blob/465073bfefae48a3081f07a4dff80ef6a16bf2f2/Server/ChatEndpoint.cs#L62C19-L62C32).

### Batch Endpoint `"/batch":POST`
- Code: [BatchEndpoint.cs](https://github.com/Lyrcaxis/Llamba/blob/main/Server/BatchEndpoint.cs)
- Expects [QueryBatch](https://github.com/Lyrcaxis/Llamba/blob/465073bfefae48a3081f07a4dff80ef6a16bf2f2/Server/BatchEndpoint.cs#L118) as the HTTP Request's body.
- Outputs [BatchResponse](https://github.com/Lyrcaxis/Llamba/blob/465073bfefae48a3081f07a4dff80ef6a16bf2f2/Server/BatchEndpoint.cs#L109) with the mapped ids and [LocalResponses](https://github.com/Lyrcaxis/Llamba/blob/465073bfefae48a3081f07a4dff80ef6a16bf2f2/Server/ChatEndpoint.cs#L62C19-L62C32).
###### Note: Query Batches can contain both Chat & Completion Queries. In this case, the Completion queries will obtain an ID first.


### (*Beta*) Classification Endpoint `"/classify":POST`
- Code: [ClassificationEndpoint.cs](https://github.com/Lyrcaxis/Llamba/blob/main/Server/ClassificationEndpoint.cs)
- Expects [ClassificationQuery](https://github.com/Lyrcaxis/Llamba/blob/465073bfefae48a3081f07a4dff80ef6a16bf2f2/Server/ClassificationEndpoint.cs#L70) as the HTTP Request's body.
- Outputs string with **the index** of the option that was chosen by the LLM.
###### Note: The classification endpoint probably needs user customization before usage.
