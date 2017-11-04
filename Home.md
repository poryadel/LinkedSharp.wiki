# Welcome to the LinkedSharp wiki!

Linkedin C# API SDK
This is an open source 3rd party C# SDK to connect with <a href="https://developer.linkedin.com/docs"> Linkedin API </a>for get full profile (or company pages) info by <a href="https://developer.linkedin.com/docs/signin-with-linkedin">Sign In with LinkedIn</a> with OAuth2 2017 and <a href="https://developer.linkedin.com/docs/share-on-linkedin">share post</a> or <a href="https://developer.linkedin.com/docs/company-pages">Manage company pages</a> easily.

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
## Share To Linkedin ##
For Sharing text content to Linkedin you have to create object from class `LinkedInTextPost`.
it has some field that <a href="https://developer.linkedin.com/docs/share-on-linkedin">Linkedin API Doc</a> can told you better.

**This is an example for creating object for text post in linkedin:**
```C#
Linkedin.LinkedInTextPost newPost = new Linkedin.LinkedInTextPost()
{
      comment = text,
      visibility = new Linkedin.Visibility
      {
          code = "anyone"
      }
};
```
In the `LinkedInTextPost` Class, you have to set an object that named `visibility`. That's a collection of visibility information about the share.

**One of the following values:**
* **anyone**:  Share will be visible to all members.
* **connections-only**:  Share will only be visible to connections of the member performing the share.
 
This field is required in all sharing calls.

***

## Sharing media base content to Linkedin:

Linkedin dose not support to share media (Image or video) directly to Linkedin via API.
But you can set a card that has Image, Link, Title and description.
For do that you have to create an object from `LinkedInContentPost` Class.
**This is an example for creating object for media base post in linkedin:**

```C#
                Linkedin.LinkedInContentPost newpost = new Linkedin.LinkedInContentPost()
                {
                    comment = text,
                    visibility = new Linkedin.Visibility
                    {
                        code = "anyone"
                    },
                    content = new Linkedin.Content
                    {
                        description = descTitle,
                        title = "Video Attachment",
                        submittedUrl = VideoFileThumbnail,
                        submittedImageUrl = ImageThumbnalclientAddress
                    }
                };
```
In `LinkedInContentPost` class you have to set an object that named `content`. that's a class in `Linkedin` namespace named `Content` that has some fields:
* **title:** The title of the content being shared. **It has 200 chars limits!**
* **description:** The description of the content being shared. **It has 256 chars limits!**
* **submittedUrl:** A fully qualified URL for the content being shared.
* **submittedImageUrl:** A fully qualified URL to a thumbnail image to accompany the shared content. **The image should be at least 80 x 150px for best results.**

**Note:** All `comment` field in `LinkedInContentPost` or `LinkedInTextPost` has 700 chars limits.

After creating your post content object you can just pass the content object and AccessToken to `UpdateStatusAsync` for share your content to your account.
**Example:**
```C#
                var Result = await Linkedin.Post.UpdateStatusAsync("AccessToken", newpost);
```
If your content post to Linkedin successfully, `UpdateStatusAsync` returns you an object from `ResponsePost` that has 3 fields:
* **updateKey:** The `updateKey` is a unique ID for the shared content posting that was just created. 
* **updateURL:** The `updateURL` value is a direct link to the newly shared content on LinkedIn.com that you can direct the user's web browser to.
* **JsonResult:** If you set the third parameter of `UpdateStatusAsync` (Optional) `True`, you get the exact JSON that Linkedin gives to you. you can use this for checking errors!
