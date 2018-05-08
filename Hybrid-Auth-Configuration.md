## Google

First you need to create API credentials Google Console.  
To do so, please 

Go to: https://console.developers.google.com  
Select Credentials Tab   
Click on Create Credentials  
Select OAuth client ID  

![hybrid-auth-google-1](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-1.png)

Select Web Application Type  
and specify the return URL in the following format:    
http://yourdomain.com/hybrid/?hauth.done=Google  
or if you have HTTPS enabled, then: https://yourdomain.com/hybrid/?hauth.done=Google

![hybrid-auth-google-2](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-2.png)

Your API client ID and client secret should appear in the modal

![hybrid-auth-google-3](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-3.png)

You should now use newly created API credentials. Please edit file: includes/hybridauth.inc.php like following:

![hybrid-auth-google-4](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-4.png)

Make sure that you don't insert additional spaces before or after the credentials values while copying and pasting.

After that go to admin panel -> System -> Members -> and switch on "Enable HybridAuth" option:  

![hybrid-auth-google-5](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-5.png)

After that go to registration page and click on the cool red button to register via your Google account:  

![hybrid-auth-google-6](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-6.png)
