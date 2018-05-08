## Before you start
You first need to enable Hybrid Auth option. To do so: go to admin panel -> System -> Members -> and switch on "Enable HybridAuth" option:  

![hybrid-auth-google-5](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-5.png)
## Google

* Go to: https://console.developers.google.com  
* Select Credentials Tab   
* Click on Create Credentials  
* Select OAuth client ID  

![hybrid-auth-google-1](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-1.png)

* Select Web Application Type  
* and specify the return URL in the format: http://yourdomain.com/hybrid/?hauth.done=Google  
or if you have HTTPS enabled, then: https://yourdomain.com/hybrid/?hauth.done=Google

![hybrid-auth-google-2](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-2.png)

* Your API client ID and client secret should appear in the modal

![hybrid-auth-google-3](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-3.png)

* You should now use newly created API credentials. Please edit file: includes/hybridauth.inc.php like following  
_Make sure that you don't insert additional spaces before or after the credentials values while copying and pasting._

![hybrid-auth-google-4](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-4.png)

* After that go to registration page and click on the cool red button to register via your Google account:  

![hybrid-auth-google-6](https://static.intelliants.com/wiki/hybrid-auth/hybrid-auth-google-6.png)

## Facebook

* Go to  
https://developers.facebook.com/apps  

* Click on Add a New App button

![hybrid-auth-facebook-1](https://user-images.githubusercontent.com/7892851/39754266-706f63e2-52e3-11e8-8f55-892fdf29ac13.png)

* Give a name for you App and specify the contact email

![hybrid-auth-facebook-2](https://user-images.githubusercontent.com/7892851/39754252-6ee7a0d4-52e3-11e8-9386-5e06efbb8a6b.png)

* On the App configuration page Set Up Facebook Login Product

![hybrid-auth-facebook-3](https://user-images.githubusercontent.com/7892851/39754253-6f0a8fb8-52e3-11e8-94c4-4539d5b18431.png)

* Then click on Settings tab under the Facebook Login product  
* and enter Valid OAuth Redirect URLs. The format is https://yourdomain.com/hybrid/?hauth_done=Facebook  
* Save Changes

**IMPORTANT**: Facebook supports HTTPS ONLY, HTTP is not supported anymore.

![hybrid-auth-facebook-4](https://user-images.githubusercontent.com/7892851/39754254-6f2b70ac-52e3-11e8-955d-4e812d5590cc.png)

* Then go select Basic tab under Settings tab  
* and click on Add Platform 

![hybrid-auth-facebook-5](https://user-images.githubusercontent.com/7892851/39754255-6f4cedd6-52e3-11e8-8eee-544539217622.png)

* Select Website platform

![hybrid-auth-facebook-6](https://user-images.githubusercontent.com/7892851/39754257-6f6f37ba-52e3-11e8-9982-02e23e07d719.png)

* New input field will appear bellow. Enter the URL of your website  
* Then enter domain name to App Domains field  

_For Example: Site URL: https://domain.com/ App Domain: domain.com_

_Don't forget to save changes_

![hybrid-auth-facebook-7](https://user-images.githubusercontent.com/7892851/39754260-6f98f38e-52e3-11e8-978b-f503366939c3.png)

* Copy the App ID and App Secret

![hybrid-auth-facebook-8](https://user-images.githubusercontent.com/7892851/39754261-6fb93b6c-52e3-11e8-9335-1c565d8e2d00.png)

* Specify Privacy Policy URL to be able to change the status of your App to Live

![hybrid-auth-facebook-11](https://user-images.githubusercontent.com/7892851/39754264-7026a17a-52e3-11e8-8db4-bf28376713a3.png)

* Click on Status switcher, select the category in the modal and confirm

![hybrid-auth-facebook-12](https://user-images.githubusercontent.com/7892851/39754265-704ae06c-52e3-11e8-8454-6717b2ea797f.png)

* in `/includes/hybridauth.inc.php` file find lines below

![hybrid-auth-facebook-9](https://user-images.githubusercontent.com/7892851/39754262-6fdd0330-52e3-11e8-8f13-b28d4b394d8b.png)

* Paste App credentials like below  
_Make sure you have removed trailing slashes `//`_

![hybrid-auth-facebook-10](https://user-images.githubusercontent.com/7892851/39754263-700281c8-52e3-11e8-8f4d-e3b237011444.png)

* Now users can sign up via their Facebook accounts  

![image](https://user-images.githubusercontent.com/7892851/39755436-a3215b5c-52e7-11e8-95ec-323255f54567.png)
