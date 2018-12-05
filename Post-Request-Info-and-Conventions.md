# About Post Requests:
The difference between GET and POST request methods is that with a GET request the data you wish to pass to the endpoint is done by modifying the url itself, by adding parameters to it.

With a POST any data you wish to send to the endpoint must be in the body of the request.<br>
The server would need to know what the format of the body of the request was and parse it as appropriate.<br>

Meaning:
We need to specify Post Conventions to be used between the Client side and the Server side, in-order to parse requests
correctly.
# Conventions:
### Headers shouldn't have capital letters.
### Headers shouldn't have white spaces.
### Headers containing more than 1 words should use underline ("_") to separate words.

### post request- add a renting spot:
a json string with the format:
{"city":"somestring","street":"somestring","start_time":"time string","end_time":"time string","price":"number string","spot_num":"number string"}

* time string is a 24 hour format "xx:xx"

* spot num can me null


#### See also: https://www.w3schools.com/tags/ref_httpmethods.asp