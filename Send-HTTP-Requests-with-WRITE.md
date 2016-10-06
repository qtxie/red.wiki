## Send HTTP Requests with WRITE

WRITE can be used to send HTTP GET and POST requests.

The default behavior is to assume the post data should be considered as `application/x-www-form-urlencoded`, this can be changed by setting the http headers.

**Spec**

	write url [
		POST | PUT | GET		;-- http method: POST, PUT and GET (word!)
		headers [			;-- (optional) http header fields (block!)
			name: value 	;-- name (any-word!), value (any-string!)
			...
		]
		options [			;-- (optional) http request options (block!)
			redirect?: true | false ;-- TRUE by default
		]
		data				;-- (optional) data to be sent (string! binary!)
	]

**Example**

	read http://httpbin.org/get                           ;-- GET request

	read/info http://httpbin.org/get [                    ;-- GET request with custom headers
		GET
		headers [
			Content-type: "text/x-rebol"
			Header-Test: "abc"
		]
		options [
			redirect?: no
		]
	]

	write http://httpbin.org/post "test data"              ;-- POST request

	write http://httpbin.org/post [POST #{abcd1234}]

	write http://httpbin.org/post [
		POST
		headers [
			Content-type: "text/x-rebol"
			Header-Test: "abc"
		]
		options [
			redirect?: no
		]
		"test 123"
	]