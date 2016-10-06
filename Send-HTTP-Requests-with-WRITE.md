## Send HTTP Requests with WRITE

WRITE can be used to send HTTP GET and POST requests.

The default behavior is to assume the post data should be considered as `application/x-www-form-urlencoded`, this can be changed by setting the http headers.

**Spec**

	write url [
		POST|GET			;-- http method: POST, GET (word!)
		headers [			;-- http header fields (block!,optional)
			name: value 	;-- name (any-word!), value (any-string!)
			...
		]
		options [			;-- http request options (block!, optional)
			redirect?: true | false ;-- TRUE by default
		]
		data				;-- data to be sent (string! binary!)
	]

**Example**

	result: write http://httpbin.org/post [POST #{abcd1234}]

	result: write http://httpbin.org/post [
		POST
		header [
			Content-type: "text/x-rebol"
			Header-Test: "abc"
		]
		option [
			redirect?: no
		]
		"test 123"
	]