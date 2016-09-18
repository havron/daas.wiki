Hi, I had a question about writing the services. We are writing django views for each url that handles GET and POST requests, but how can we send to the controller that the request is GET/POST with just the urls? I'm trying to check that the request is indeed a GET request before actually retrieving the object, but if we're just making urls, typing in something like /api/users/1 does not specify the request and the check for the type of request fails.

ianzheng [16:45]  
request.method tells you that. Also diagnosed controllers are called view.

[16:46]  
Django*

[16:48]  
"Typing url in browser" is making a GET request.

cyt3ea [16:51]  
Okay yeah, but how can you pass in things for the post method with just the url?

ianzheng [16:53]  
You can use tool like Python requests, Google Postman to send POST requests

[16:54]  
I think Postman is the easiest option.

cyt3ea [16:57]  
Oh okay, that makes much more sense to use that to test if the apis ate working. Thanks Ian!

ianzheng [17:01]  
No problem! Good luck



agupta [22:51]  
Should the services of Project 2 provide the ability to delete models as well? (edited)

tp3ks [23:01]  
Yes they should

If I make a POST request to the API using Postman, Django gives an error saying that you need to have a CSRF token. Is Postman supposed to get this token and pass it for all the POST calls or should CSRF be disabled on Django's side? (edited)

ianzheng [13:02]  
just comment out the csrfmiddleware in settings.py




quick question: is returning a json string representing an object via a HttpResponse sufficient for GETs? @wangwylie (edited)

ianzheng [13:21]  
A better practice would be to use Django jsonresponse directly.

saltzmanj [13:23]  
Got it. Is this how “real" REST APIs work? Seems oddly simple

ianzheng [13:29]  
The idea of rest also has some other components but as said, it is more of an idea. The implementation in this case is easy because Django already provide all those handy tools like urls routing, object serialization etc. for you.

tp3ks [13:35]  
The "hard" part is designing what the contents of the request args and response fields are. Do they allow you to build the higher level parts of your app? At this point you're not sure because you haven't fully designed the rest of your app. Likely you'll come back in future projects and iterate on what you've done here.


When I try using the mod-wsgi --url-alias command, I get a 403 not found error for my static files in my browser

wangwylie [16:17]  
Did you set your STATIC_URL / STATIC_ROOT in settings.py

it looks perhaps like you have the args to --url-alias backwards.

[17:23]  
The first arg is the URL prefix the files will be served at.

[17:23]  
The second arg is the path in the file system to the static files.

aton [17:25]  
I couldn't find the documentation for url alias

tp3ks [17:26]  
http://blog.dscpl.com.au/2015/04/introducing-modwsgi-express.html?m=1
 blog.dscpl.com.au
Introducing mod_wsgi-express.
The Apache/mod_wsgi project is now over 8 years old. Long gone are the days when it was viewed as being the new cool thing to use. These day... 



