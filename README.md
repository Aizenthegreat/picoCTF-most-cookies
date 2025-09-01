# picoCTF-most-cookies





Difficulty
------------------------------
medium
------------------------------

Type 
------------------------
web exploitation
------------------------

Description
----------------------
Alright, enough of using my own encryption. Flask session cookies should be plenty secure! server.py http://mercury.picoctf.net:18835/
------------------------

The steps i took were the following 

1. A site and a server(python code) was given 
	
	Its also important to ask 
	
	What is flask  - 
	Flask is a lightweight web framework written in Python. It’s designed to be simple, flexible, and easy to get started with, making it a popular choice for building web applications, APIs, and microservices.
	
	What it does  - 
	Defines how URLs are handled 
	Dynamic HTML rendering through Jinja2
	Handles HTTP methods and data 
	Stores cookies 
	
	Its good because its 
	minimal
	Extensible 
	And good for small to medium -sized web apps




2. 	If this is anything like cookie monster, a cookie of some kind is of course involved. 
I immediately went inside the source code and looked for any cookies inside the webpage.
<img width="692" height="922" alt="image" src="https://github.com/user-attachments/assets/2663ce6a-a096-4541-b326-7f7981567142" />



   
3. 	Cookie value - eyJ2ZXJ5X2F1dGgiOiJibGFuayJ9.aLSl2g.a7TAe-FSPZxS1oynM3E5I2WHqYw
	As you can see, we do have a cookie. 
	
	After some digging, the cookie value I obtained is not like any I have seen before. Its a JWT or a Json web token. 
	
	 Header - eyJ2ZXJ5X2F1dGgiOiJibGFuayJ9
   Payload - aLSl2g
	 Signature - a7TAe-FSPZxS1oynM3E5I2WHqYw
	
	Interesting fact, JWTs are usually signed not traditionally encrypted. So you can read the payload but cant tamper with it
	Although less common, JWTs can be encrypted.
	
	From the format of the cookie value it appears to be a signed JWT. I know this because the first part of the token is in base64, if it was encrypted it wouldn’t be readable. 
	
	To decode the cookie value I headed to jwt.io. (work smarter not harder)
<img width="1772" height="535" alt="image" src="https://github.com/user-attachments/assets/878b325c-da81-466f-85b9-5f399a707915" />





   4. 	Still no luck. 
Entering the value into the web site generated for the ctf also generated nothing
<img width="962" height="666" alt="image" src="https://github.com/user-attachments/assets/b4a03590-cbaf-42f1-979b-47162ecbbb68" />
	But hey, it was worth a shot.
	
	Time to look at the server code. 
	Seeing a list of cookies, and with the word snickerdoodle greyed out on the page. I enetred one of the cookies ("chocolate chip") listed into the search bar. 
 <img width="1863" height="251" alt="image" src="https://github.com/user-attachments/assets/125547b1-403a-42c8-8b0a-acd66a8e9b9e" />
 <img width="1086" height="471" alt="image" src="https://github.com/user-attachments/assets/1e961e76-e45c-42a4-854e-7b666ed31de7" />




5.	Perhaps one  of the cookies is what im looking for 
	
	  
	 several attempts, of trying every cookie, no luck.

	After a closer look at the server code and some google time, it seems we need to use the logic from the flasks secure cookie session interface to encode and decode cookies
	 
	Now that we know we need to essentially create our own cookie, what value do we put inside the cookie?
	Look no further then line 47. 
<img width="991" height="98" alt="image" src="https://github.com/user-attachments/assets/312be4cb-9c35-4f8b-9d99-10f12976f313" />


6. 	Session and check are what we need to set inside the cookie. 
	
 So to recap, we need some way that we can try each "secret key" until it finds the correct one. Once it has, it will need to encode a new cookie with admin privileges.
	
It sounds like we need  a script. 

My python is a little rusty, so bare with me. 
<img width="1690" height="862" alt="image" src="https://github.com/user-attachments/assets/530793ed-99eb-4c69-a55c-2f244cf8f3a5" />





7. Now when we run it, it will should tell us the secret key and our new session cookie
   <img width="1675" height="883" alt="image" src="https://github.com/user-attachments/assets/6fb4e8c8-079a-4039-b19a-59c3691d7e18" />
   Perfect, 
Now we just need to replace our session cookie value with our admin value and were all set

picoCTF{pwn_4ll_th3_cook1E5_743c20eb}








  




