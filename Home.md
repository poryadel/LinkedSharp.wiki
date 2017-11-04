# Welcome to the LinkedSharp wiki!# 

Linkedin C# API SDK
> This is an open source 3rd party C# SDK to connect with <a href="https://developer.linkedin.com/docs"> Linkedin API </a>for get full profile (or company pages) info by <a href="https://developer.linkedin.com/docs/signin-with-linkedin">Sign In with LinkedIn</a> with OAuth2 2017 and <a href="https://developer.linkedin.com/docs/share-on-linkedin">share post</a> or <a href="https://developer.linkedin.com/docs/company-pages">Manage company pages</a> easily.

I strongly recommend to read <a href="https://developer.linkedin.com/docs">Linkedin API Docs</a> First
***
## Authenticating ##
Ok Let's Get the URL for getting permission in Linkedin website.

**Get The Authorize URL:**
```C#
Var AuthorizeUrl = Linkedin.Authenticating.GetLinkedinAuthorizationURL(ClientId, CallBackURL)
```


