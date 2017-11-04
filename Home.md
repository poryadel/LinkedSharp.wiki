# Welcome to the LinkedSharp wiki!

Linkedin C# API SDK
> This is an open source 3rd party C# SDK to connect with <a href="https://developer.linkedin.com/docs"> Linkedin API </a>for get full profile (or company pages) info by <a href="https://developer.linkedin.com/docs/signin-with-linkedin">Sign In with LinkedIn</a> with OAuth2 2017 and <a href="https://developer.linkedin.com/docs/share-on-linkedin">share post</a> or <a href="https://developer.linkedin.com/docs/company-pages">Manage company pages</a> easily.

I strongly recommend to read <a href="https://developer.linkedin.com/docs">Linkedin API Docs</a> First
***
## Authenticating ##
Ok Let's Get the URL for getting permission in Linkedin website.

**Get The Authorize URL:**
```C#
var AuthorizeUrl = Linkedin.Authenticating.GetLinkedinAuthorizationURL(ClientId, CallBackURL)
```
**Note:** For use some permission first you need to go in your <a href="https://www.linkedin.com/developer/apps"> application Page</a> in Linkedin. and checked them:
![](https://kookkon.com/images/git1.png)

***

After getting permission from Linkedin, Linkedin website will redirect you to your CallBackURL and gets you 2 parameters:
"code" and "state".
You need to exchange code and your app keys for an Access Token.
To do that you have to Call this method:
```C#
var Result = await Linkedin.Authenticating.GetAccessTokenAsync(ClientId, ClientSecretId, code, CallbackUrl);
```
If your Keys and code are valid, this method gives you a class of `LinkedInAccessTokenResponse`:

![](https://kookkon.com/images/git2.png)

In this class you can see AccessToken that lives until `ActiveUntil` DateTime.
After all you can check that your AccessToken is valid to use or not with `TokenValidationAsync` method:

```C#
bool isOkay = await Linkedin.Authenticating.TokenValidationAsync(AccessToken);
```
***
## Share In Linkedin ##