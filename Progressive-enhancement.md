## Progressive Enhancement

```javascript
let PE = "Progressive Enhancement";
let userAgent = "A program inside the html that identifies the type of device ";
```

**Progressive Enhancement** is a design principle with the intention to start off with a strong foundation for an application or website. What it really means is that the application/website should work on any device. From a Kindle to an Iphone 12 it doesn't matter which device, as long as it works. 

If we take the example of a Kindle, we know it doesn't have the same capabilities as the newest smartphone of laptop, but PE isn't about how it looks, but it's about the functionality. Does it work? The more capable device the more features there can be added to enhance the user experience. So the **User Agent** will check if the device can run CSS and Javascript besides the HTML.

Because of PE a lot of users with old technologie will still be able to visit websites. It is not a must to have to most advanced tech. This is why PE works within 3 layers.

1. Html (basic)
2. Html + CSS (standard)
3. Html + CSS + Js (pro)

## Html
### Features
* Sends a form to the server
* Submit the new user
* Check user profile

When there is only HTML available it will look like a plain website with no styling on it and no interaction of some sort. Yet, everything will work on the application or website. The functionality is the same if css is added.

By only using HTML, the view will be quite boring. But the main purpose of the application can still be used. By using HTML, writing semantic code is very important because every HTML element has his own value. Take a form for example, if the code for the form isn't written in the right way it will not submit everything to the server. Therefore semantic writing is very important. Also to make screenreaders work, code needs to be written semantically.

```html
<main>
      <form action="registration" id="registration" method="POST">
           <fieldset class="registrationForm"> 
                <h2>Credentials</h2>
                <label for="email">Email</label>
                <input type="email" required name="email" id="email" minlength="6" maxlength="60" placeholder="test@hotmail.com">
                <label for="password">Password</label>
                <input type="password" required name="password" id="password" minlength="6" placeholder="Minimum 6 characters">
           </fieldset>
      </form>
</main>
```

## Html + CSS
### Features
* Add (responsive) layout
* Add styling 
* some sort of animations

When you have CSS enabled, the visuals will be added. and there will be a chance to make the layout responsive by using a @media query, so the  website or application will look better on phone, tablet or desktop.

When using CSS, the user experience will be optimised due the fact that it's easier and more fun to use. 

``` css
input[type=submit] {
  padding: 15px;
}

@media only screen and (max-width: 600px) and (min-width:351px) {
input[type=text]{
  padding: 8px
 }
}

@media only screen and (max-width: 350px)  {
  
input[type=submit] {
  padding:4px;
 }
}
```

## Html + CSS + Js 
### Features
* loading animations animations
* saved account in the browser history or cookies
* push input data to the database

When HTML + CSS + JS is enabled, you have a dynamic site with javascript, it can add extra stuff like interaction on the web page. When creating an account you need to fill in data which will be send the database where the account will be created and be available for recall later on. so basically the user will be created with or without JavaScript but to recall the user from the database you need Javacript.

``` javascript
// Create User on post
function createAcc(req, res) {

    let firstName = req.body.firstName;
    let lastName = req.body.lastName;
    let email = req.body.email;
    let password = req.body.password;
    let gender = req.body.gender;
    let age = req.body.age;

    let data = {
        'firstName': firstName,
        'lastName': lastName,
        'email': email,
        'password': password,
        'gender': gender,
        'age': age,
    };
```

### Sources
* Dubey, P. (2018, November 7). What is Progressive Enhancement, and why it matters. Retrieved May 15, 2021, from https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/