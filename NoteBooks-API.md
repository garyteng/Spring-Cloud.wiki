## NoteBooks API

### HTTP Post Request to add a note

- "/insertNote" 
    - Body: { "user_id": <"user_id"> , "note": <"note">}

<pre>
EX: curl -d "user_id=1&note=California is a good place" \
         -X POST "http://localhost:8080/insertNote"
</pre>


### HTTP Get Request to query notes
- "/queryNote?user_id=<"user_id">&query=<"queryString">"
<pre>
EX: curl -X GET "http://localhost:8080/queryNote?user_id=1&query=good"
</pre>
