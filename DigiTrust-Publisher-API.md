This draft page is to clarify the Publisher API.


# DigiTrust
|Method|Description|
|---|---|
|initialize| Initialize the DigiTrust library with publisher options. Invokes callback with object indicating success or failure and the user identity object on success |
|getUser | Gets the user object, if present, and returns the JSON object with encrypted ID via a callback|
|sendReset | Send a reset message to the DigiTrust frame instructing it to expire and remove the DigiTrust identity cookie.|

## DigiTrustCookie



