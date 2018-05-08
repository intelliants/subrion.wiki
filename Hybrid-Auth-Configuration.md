## Google

First you need to create API credentials Google Console.  
To do so, please 

Go to: https://console.developers.google.com  
Select Credentials Tab   
Click on Create Credentials  
Select OAuth client ID  

![hybrid-auth-google-1](https://user-images.githubusercontent.com/7892851/39739681-0b95a244-52b4-11e8-98f9-45d0009daeec.png)

Select Web Application Type  
and specify the return URL in the following format:    
http://yourdomain.com/hybrid/?hauth.done=Google  
or if you have HTTPS enabled, then: https://yourdomain.com/hybrid/?hauth.done=Google

![hybrid-auth-google-2](https://user-images.githubusercontent.com/7892851/39739682-0bbbe602-52b4-11e8-906c-608f0d0fd204.png)

Your API client ID and client secret should appear in the modal

![hybrid-auth-google-3](https://user-images.githubusercontent.com/7892851/39739683-0bdf63de-52b4-11e8-870c-5b82e76f1f16.png)

You should now use newly created API credentials. Please edit file: includes/hybridauth.inc.php like following:

![hybrid-auth-google-4](https://user-images.githubusercontent.com/7892851/39739684-0c033eda-52b4-11e8-9ab5-be8d0730ac5c.png)

Make sure that you don't insert additional spaces before or after the credentials values while copying and pasting.

After that go to admin panel -> System -> Members -> and switch on "Enable HybridAuth" option:  

![hybrid-auth-google-5](https://user-images.githubusercontent.com/7892851/39739685-0c280bd4-52b4-11e8-931e-a4f890acc145.png)

After that go to registration page and click on the cool red button to register via your Google account:  

![hybrid-auth-google-6](https://user-images.githubusercontent.com/7892851/39739687-0c4a4154-52b4-11e8-931b-9393b1de1a69.png)
