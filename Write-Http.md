```text
write url [
    Http-Verbs      (word!)
    Http-Headers    (block! Must be set-word!, string! pair. Optional when use GET or HEAD method)
    Data            (string! binary! Optional when use GET or HEAD method)
]

probe write/info http://httpbin.org/put [
    PUT
    [Content-Type: "Content-Type: text/html; charset=utf-8"]
    "Hello Red"
]

probe write/info http://httpbin.org/put [HEAD]
```