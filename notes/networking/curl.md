# Curl

## Purpose

Transfer data using network protocols.

Commonly used for testing websites,
HTTP requests and APIs.

## Common Flags

-I : Request HTTP headers using HEAD
-i : Include response headers
-v : Verbose output
-s : Silent mode
-S : Display errors in silent mode
-L : Follow redirects
-o : Save output to specified filename
-O : Save using remote filename
-X : Specify request method
-H : Add request header
-d : Send request data
-f : Fail on HTTP errors

## Examples

curl https://example.com
curl -I https://example.com
curl -v https://example.com
curl -L https://example.com
curl -o page.html https://example.com
curl http://127.0.0.1:8001

## API Requests

GET request:

curl http://localhost:8000/api/items

POST request:

curl -X POST http://localhost:8000/api/items \
-H "Content-Type: application/json" \
-d '{"name":"test"}'

## Common HTTP Status Codes

200 : OK
201 : Created
400 : Bad request
401 : Unauthorised
403 : Forbidden
404 : Not found
500 : Internal server error
502 : Bad gateway
503 : Service unavailable

## Important Notes

GET retrieves data.
POST commonly submits or creates data.

Curl is useful for testing APIs without
using a graphical browser.
