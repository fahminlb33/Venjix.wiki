You can send data to Venjix by sending a GET/POST request to Venjix endpoint.
Let's say you have Venjix running at http://localhost:5000, how can you 
send data to Venjix?

## HTTP Verb and Content-Type

You can send a HTTP request to Venjix API either as GET or POST request.

HTTP verb | Where the data is sent | Content-Type
----------|------------------------|-------------
GET       | URL Query              | Optional or `text/plain`
POST      | Body                   | `multipart/form-data; boundary={boundary string}`
POST      | Body                   | `application/x-www-form-urlencoded`
POST      | Body                   | `application/json`

The recommended way to send data to Venjix is by sending a POST request
with `application/x-www-form-urlencoded` content.

## Authorization

Every request to Venjix API requires you to send a secret `key`. This key
must be included on every request you sent to Venjix. You can set this
secret key from **Settings** menu on admin website.

This key is required to be defined in your body, even if you didn't
save a key in **Settings** menu, you still have to send an empty
key when sending a HTTP request.

## Examples

Not sending API key.

```
curl -X POST -F 'temp=21' http://localhost:5000/api/data

400 Bad Request
{"message":"No API key is provided."}
```

Invalid API key.

```
curl -X POST -F 'key=wrong-key-here' -F 'temp=21' http://localhost:5000/api/data

401 Unauthorized
{"message":"The provided API key is invalid."}
```

Data successfully added, retuns integer value of how many data inserted
to Venjix database.

```
curl -X POST -F 'key=right-key' -F 'temp=21' http://localhost:5000/api/data

200 OK
1
```