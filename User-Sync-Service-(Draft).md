## User Sync Service

### Status

This doc is a draft proposal for comment.

### Url Scheme

```
//usync.digitru.st/userid?member={member_id}&ts={timestamp}&next={next}&token={token}
```

### Query Parameters

| name | required | description | example |
| ---- | -------- | ----------- | ------- |
| member | yes | unique member ID | nQjyizbdyF |
| ts | yes | POSIX time: elapsed seconds since Jan 1, 1970 UTC | 1528757444 |
| next | yes | url-encoded redirect URL with macros | http%3A%2F%2Fusync.example.com%2Fdigitrust%3Fid%3D%7Bid%7D%26status%3D%7Bstatus%7D |
| token | yes | see note below | 21944721d8f6279332ecc8beb61dbbc80edbb504 |

#### Member ID

The `member` parameter should be the unique member ID which was assigned to your organization on integration.

#### Timestamp

The `ts` parameter represents elapsed seconds from the Unix epoch of Jan 1, 1970 UTC until the current time of URL construction.

⚠️ User sync URLs are valid for 10 minutes, after which a 400 response code is returned.

#### Redirect URL

The `next` parameter provides the redirect destination including the substitution macros below.

##### Redirect Substitution Macros

The following substitution macros are supported in the `next` query parameter. Note that for any status code other than `success` the value of the `{id}` substitution macro will be a zero-length string ("").

| name | description | example |
| ---- | ----------- | ------- |
| `{id}` | URL-encoded DigiTrust ID (unencrypted) | VJ%2BTjrjhnvU%3D |
| `{status}` | indicates status of the service's ability to read a .digitru.st cookie and the ID | "success", "optout", "error" |

#### Token

The `token` parameter is used to validate the calling entity as an active and valid DigiTrust platform member.

The value should be the hex-encoded SHA1 hash produced by concatenating all of the following inputs without separators.

| input | example |
| ----- | ------- |
| member id | nQjyizbdyF |
| timestamp | 1528757444 |
| next | http%3A%2F%2Fusync.example.com%2Fdigitrust%3Fid%3D%7Bid%7D%26status%3D%7Bstatus%7D |
| member secret | bhV4qTO2F48Ze6YCp8tC67FjNNQJjmpE |

The above example inputs result in a `token` value of `6a084e2aa34f3425d08da9499d561bc163fd2216`.

### Behavior

In the success case a 302 redirect is issued to the value of the `next` parameter with macro substitutions.

### Status Codes

| code | notes |
| ---- | ----- |
| 302 | redirect to the destination provided in the `next` query parameter |
| 400 | invalid inputs, stale timestamp, or unmatching `token` value |
| 50X | server errors |****