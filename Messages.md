Messages exchanged between frontend and backend are formatted in JSON. Each message has the following attributes.
Attribute | Description
--- | ---
"type" | Type (purpose) of the message (See deswcriptions below)
"token" | Token associated with current session

## Hello Message

After establishing a WebSocket connection the server sends a message providing the token to be used for this session.
Attribute |  Example | Description
--- | --- | ---
"type" | "Hello" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | This token should be used in all following messages in both directions


## Login Message

This must be the first message of the client providing login credentials.
Attribute |  Example | Description
--- | --- | ---
"type" | "Login" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"user" | "mike" | Username

## Welcome Message

The server sends this message as a response for the login message if the login is accepted. 
Attribute |  Example | Description
--- | --- | ---
"type" | "Welcome" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |

## Closed Message

If the login request is not accepted for any reason, the server sends this message.
Attribute |  Example | Description
--- | --- | ---
"type" | "Closed" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"reason" | "Access denied" | Reason for not granting access
