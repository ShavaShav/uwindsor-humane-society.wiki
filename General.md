h1. +External Documentation+

h2. Purpose

This website was made to be provide a system for a Humane Society. It provides an interface for users to view a database of animals - searching and filtering through animals - and make requests to adopt them. They can also surrender their own animals to the Humane Society. The website also provides the interface for administrators to approve or disprove adoptions and surrenders easily.

h2. Features

Upon entering the website, the user is greeted with a splash screen (_index.php_) which accommodates a banner and large buttons for quickly accessing our main pages. Clicking one any of the main pages will cause a menu bar to pop up, and in that menu bar the user is given the chance to register and log in. From there they can use the user friendly forms like the ones found in the "Contact Us" and "Report Cruelty" pages. These forms allow the user to contact the uWindsor Humane Society administration if they have comments, suggestions (_Contact Us_), or would like to report cruelty to the society (_Cruelty_). 

The "Adopt Animals" page presents the user with all the animals currently available for adoption. On the left hand side there are options for searching and filtering through the animals. The search box will offer suggest for animals starting with that name in the database as the user types. When the user hits "Search" a list of animals will be shown that have the search name as part of their own name (If "ro" is searched, all animals containing "ro" will be returned ("Rocco", "Jethro" etc). Below the search box, there is a filter box. The user can filter which animals are shown based on attributes chosen (color, age, etc). The animals currently shown can be dragged into the "wishlist" box, which will be stored in the user's cookie persistently. Animals can be removed from the wishlist, and if they are logged in, the user can request to adopt an animal from their wishlist. Also, the logged in user can make requests to surrender their own animals to the society by going to the surrender.php ("Surrender Animals"). These adoption and surrender requests are handled manually by the administration, so wait for an email regarding the status of your requests.

_*Note to Professor Preney and graders*_: Use the administrator accounted provided in the project submission to test out the admin features, such as approving or denying your user requests. To test regular user function, an account can be created using the register button in the navbar.
* Username: admin
* Password: Preney334

h1. +Internal Documentation+

h2. The Database

Our database uses 4 tables : Users, Animals, Surrenders, and Adoptions. Their schemas are as follows.

> 1. *+Users+*
* username - varchar(80) (PRIMARY KEY)
* password - varchar(255)
* email - varchar(50)

> 2. *+Animals+*
* id - int(5) (PRIMARY KEY)
* name - varchar(25)
* species - varchar(15)
* age - int(3)
* gender - varchar(6)
* altered - varchar(3)
* size - varchar(6)
* primary_color - varchar(15)
* secondary_color - varchar(15)

> 3. +*Surrenders*+
* id - int(5) (PRIMARY KEY)
* name - varchar(25)
* species - varchar(15)
* age - int(3)
* gender - varchar(6)
* altered - varchar(3)
* size - varchar(6)
* primary_color - varchar(15)
* secondary_color - varchar(15)
* username - varchar(80) (FOREIGN KEY to Users.username) (NULL ON DELETE, CASCADE ON UPDATE)

> 4. +*Adoptions*+
* id - int(5) (PRIMARY COMPOSITE KEY) (FOREIGN KEY to Animals.id) (CASCADE ON DELETE, CASCADE ON UPDATE)
* username - varchar(80) (PRIMARY COMPOSITE KEY) (FOREIGN KEY to Users.username) (CASCADE ON DELETE, CASCADE ON UPDATE)

h2. Configuration from scratch

After database initialization, we just need to have the following file structure and set up config.php. There are no special run-once PHP scripts.

h3. File Structure

You will need to set up your directory as follows:

<pre>
root
 |--config.php (site-wide settings/variables) *** This is the only file that needs to be kept out of public_html
 |--README.txt
 |--private_html
     |--img
         |--layout
         |--animals
         |--surrenders
         |--content
         |--svg
 |--public_html
     |--js
     |--css
     |--index.php (entry point)
     |--resources
         |--lib
         |--templates
         |--classes
</pre>

* All pages should go in public_html, and the PHP logic should be put into resources/lib/. Common PHP template code should go into resources/templates/. We can also put 3rd-party library (e.g. jquery) into resources/lib/.
* All user uploaded images are kept in private_html. This is so that sensitive user content cannot be navigated to (security).
* All directories in public_html contain an empty index.php (besides the one shown above) so that a list of files cannot be obtained.

Using this structure should help to separate our site logically (and keep unwanted users out of our config variables)

h2. config.php

This contains some hard-coded global constants that will be used, and must be kept private.
This file MUST be placed in the directory above public_html. Set $DB to your own database credentials.
Add your username from the Users table to the list in $ADMIN to give yourself admin access.

* $DB - Database credentials
* $IMG_PATH, $TEMPLATES_PATH, $LIB_PATH - paths to common folders
* $ADMIN - List of Admin usernames

h2. public_html & private_html Usage

Since we use a lot of PHP to insert html code, a lot of our files will be located in public_html. The two things we will keep outside of public_html are config.php (because it contains important admin information) and animal images that users have uploaded. The reason for this is that the images uploaded by users are sensitive and we do not want users to be able to navigate to or download them outside of our sites functionality. In our public_html directories that we do not want to be able to navigate to, we have placed an empty index.php file. The reason for this is so that users cannot obtain a list of files currently located in the directory (as index.php will be by default loaded and it is an empty file).

h2. Preventing XSS attacks

Our database uses PDO for access, and binds the parameters to ensure that user input is of the proper type (see database.php).
All POST and GET requests that are vulnerable to user input are stripped of html and tags using the htmlspecialchars() and strip_tags() php functions. This can be seen on any user input page (ie: contact us) to ensure the user is not trying to inject html/php code.

h2. Database Usage

Our database is used extensively in the website. Aside from storing persistent login information, it is used for the adoption/surrender system. 

Animals up for adoption are placed in the Animals Table. When a user wants to adopt an animal, their username and the animal's id are inserted into the Adoptions Table. This allows us to efficiently map users to the animals they want.

_Surrenders_ are stored temporarily in their own separate table. Despite having the same structure as animals, they have a username attribute for the user that gave the animal up, which is linked by foreign key. If the user is removed from the database, the animal is kept and the username is NULLed.

Due to the way these tables are set up, _*only*_ the administrators can deal  with adoptions and surrenders. After a user requests to adopt, the admin can can delete the animal from the the Animals table, which cascade deletes all Adoption entries belong to animal id. This will lead to a confirmation email being sent out to the chosen user, and denial emails to all other users. Surrenders work similarly, except that the surrendered animal will be moved to the Animals table, or deleted if they are denied. This is all done automatically through the php script (*_pending_handler.php_*)

Many php functions were developed to make it simple to query the database for common things (see database.php)

h2. Error and Invalid Input Feedback

The site provides feedback whenever a user makes an error in input or we cannot fulfill a request. When a user is not authorized to view a page, they will be presented with an alternative page by the invoked php script explaining why they were denied access. For surrender.php and user_details.php, the user must be logged in. For pending_requests.php, the user must be logged in and an administrator.

h2. SVG Usage

Our logos and silhouette images on our index page use svg images. The main reasoning behind this choice was to use the vector properties of the image to be able to scale as well as to use the class based css properties you can use with this file type. The ladder was not implemented due to issues and time constraing. But we had planned to have the silhouette images on the buttons to light up when the mouse hovered over them by setting a class name to the svg image properties using in-line svg code and using the css fill function.

h2. Form Validation

On form pages (contactus.php, cruelty.php, surrender.php, and also the login/registration forms in the menubar - common.php), forms are checked on the client side to make sure they are filled out if necessary, using the html "required" attribute. A message is displayed to user prompting for input.

In the handlers for login and registration, there is also a series of checks (html/javascript client side checks can be disabled). These checks will send feedback to the user on a message page based on the input data (ie: incorrect format.). It will also notify of successful login or registration. Validity of input is checked via comparison, string length, and regular expression to ensure it matches the required format necessary based on our database tables. These checks can be seen in the registration handler resources/lib/register_handler.php.

h2. Form Auto-Repopulation

To repopulate forms, we have set up functions to set global session variable for each input in a form. There is an attribute for form input called value that you can set to this variable which will be loaded into the inputfield when the form is loaded. The variable will either be empty, or set to a session variable relating to each input. The session variable is set using the function post_session_field which checks if the relative input was posted. The variable used to set the value in the form is then set using the session_field function. By default, the variable will be an empty string on first page load. Submitting the form for the first time will post the input to $_POST.  If there was no post for that input, then the default value is an empty string. In this way, we can use the function to set the variable related to forms that don't need resubmission. The form will then have that value so the user does not need to refill. The files related to this are form_fill.php in resources/lib/, common.php in resources/templates/, and both register_confirmation.php and login_confirmation.php which are both in public_html. Currently only the login and register forms auto repopulate. Work was done for contact pages as well but ran into trouble and ran out of time.

h2. Javascript Editor Usage

TinyMCE has been used in our contact forms on pages *_cruelty.php_* and *_contactus.php_* to provide the user with a friendly interface for sending a message. The reason behind this implementation isn't just because it was a requirement for our project. TinyMCE offers formatting tools like making text bold, italicized, underlined, or even sorting lists into ordered or unordered. The plugins we chose to go with are paragraph alignment and manipulation, alongside adding a word counter on the bottom right side of the TinyMCE box. This has been done to improve the flexibility of our project.

h2. AJAX Usage

AJAX is used extensively on the website. Typically, a javascript calls a php script that usually queries the database and returns html that is inserted into the page using the invoking javascript. We use vanilla javascript and php for these calls. Some specific uses are:

1 Generating and filtering animal divs on adopt.php
* Click listener is attached to "filter" button in filter.js
* On click, filterHandler() is called, which forms a POST request string from the filter fields.
* This POST is sent to filter_handler.php, which goes through the POST args and puts them in an array.
* A database function (getFilteredAnimals()) is called that takes the filters, and forms WHERE clauses from them and runs a query that selects all animals matching them, returning them to filter_handler.php.
* This array is iterated through, and the animal divs containing the image, and animal details in HTML printed.
* filter.js receives these as a response, and puts them in the main animal box on adopt.php

2 Generating the animal divs for the wishlist on adopt.php
* wishlist.js contains methods that handle events such as inserting animal into wishlist, removing from wishlist, requesting adoptions from wishlist, and displaying the wishlist. They all work generally the same way, using PHP to set the cookies, but are triggered differently.
* show_wishlist.php handles the AJAX request by checking the post variable for the desired action.
* Inserts and removes involve taking the animal's name, id and image and putting them into a session variable array.
* Requesting adoption involved a call to the database that passes the user's name and animal id and echoing a message back indicating if successful.
* Showing the wishlist involves calling a function in animal.php that prints a limited animal div (only the name and picture)
* wishlist.js just prints the return of insert/remove/request, prints the current count and then calls showWishlist().

3 Auto-completion of Search field on adopt.php
* animalSearch.js attaches event listeners to the search field on load. One that listens for key events and one that listens for submit button clicks.
* On key events, whatever is in the textfield is sent to animalSearch_handler.php to query the database for animals with names starting with the input string. The first name returned is placed below the search box as a suggestion.
* On clicking submit, a similar query is made for animals with name "containing" the input string. THe resulting animals are placed in the animal box using the template in animal.php

4 Generating the content for pending_requests.php
* On page load, ajax functions are called which send requests to pending_handler.php to get the pending adoptions and pending surrenders. 
* Pending adoptions involved querying the Adoptions table, joining Users to Animals, and returning user and animal data for each adoption in an animal div (animal.php)
* Pending surrenders simply lookup all the animals in Surrenders table and return them same as Adoptions.
* In addition, a third ajax request involves confirming or denying surrenders and adoptions. The javascript gets the button id and sends it as an argument pending_requests.php. Depending on the button, a variety of things are done, following the basic format: Confirm or Deny an adoption or surrender, which adds, removes, and moves entries in various tables. They also use the php mail() function to send out emails to all users effected by the confirmation/denial.

h2. Non-AJAX Javascript Usage

Javascript is used to check if two passwords are the same (password-check) and displays a appropriate message to the user through a window alert. See form_check.js 

On adopt.php, we use non-AJAX javascript to make the animal divs drag-and-droppable. We modeled this javascript on assignment 3. Dragstart event listeners are attached to each "animal div" currently in the main content area. Dragover and Drop event listeners are attached to the "wishlist" area. When the user initiates a dragstart, the id of the animal is stored, and when they are dropped in the wishlist the id is passed to a seperate AJAX function that generates a less detailed animal div, detailed above. See wishlist.js

On the home page (index.php), we show a greeting to the user that changes depending on the time of day. index.js uses the standard Date object to obtain the hour and switch the "greetingBox" div to say things like "Good morning" and "Have a nice evening!" based on the time of day.

h2. CSS Usage

CSS is used on every page visible to the user. We accomplish site-wide css through root.css which is included by every page. Things such as background, buttons, body (which is a white-box with blue border) are defined in root.css. Pages that need individual css tweaks, have their own css files that go by the same name. Since the cruelty, e-mail us and surrender pages have very little content, their CSS files overwrite certain body attributes from root.css in order to make the body width smaller to fit their content.  These pages also make use of the column-count attribute to spread the content over 2 columns and fill the page width. 

Transform was used to change the scale of certain components when the user hovers over them.  Most of these components will also change colors slightly when hovered over to make them stand out.

Flexbox is used organize the pages and allow for window resizing. For example, on adopt.php, The body's style is overridden to a transparent flex box, that will hold all the content as flex-items in a row-wize fashion. The Filter and search box are inside of their own column-wise flexbox, which is the first flex-item in body. The next flex-item is the Main animal flex-box, which hold's animal divs in a row-wise fashion, wrapping if there is not enough width room. The last flex-item is the wishlist, which extends from the top to the bottom of the page, displaying wishlist animals in a column-wise fashion. Similar animal box flex-box styles are used in pending_request.php.

h2. Unauthenticated Application Usage

The unauthenticated user is given a limited view of the website. They can use the "Contact Us" and "Cruelty" forms, view the animals up for adoption, and even store animals they want in a "wishlist" on the right hand side of +*adopt.php*+. The wishlist's animals are stored in the session variable as an array of animals (+id, name, and image+). This way, even unauthenticated users can have some persistence information on the site. The user will, however, be shown a page asking them to login if they try to access any pages restricted to them (*_user_details.php, surrender.php,_* and *_pending_requests.php_*)

h2. Authenticated Application Usage

The authenticated user is given additional features to the above. They are allowed to edit their details (password and email). They can request to adopt any animal on their wishlist, and will receive an e-mail if their request is confirmed or denied. In addition, they are given the capability to surrender their own animals via surrender.php, and receive emails regarding the status of these surrenders as well. Unauthenticated users are asked to sign in for this. Regular users are still presented with an "unauthorized entry" page if they try to access the pending_requests.php.

h2. Authenticated Administrative Application Usage

Administrative users are given all of the features above, in addition to access to the pending_requests.php page. From here, they are presented with a user friendly interface similar to the adopt page. They can see all the pending surrenders and adoptions that users make (as described above), and choose to approve or deny them. All the necessary database and server operations are made behind the scenes, including sending out confirmation emails to the appropriate user.

h2. Persistence of User Information State Across Sessions/Logins

As mentioned above, session variables are used to stored the wishlist, which persists across sessions/logins. This is an array of minimized "animal" object containing the name, image and id of each animal. We also use session variables to store which user is currently logged in, so that if a user leaves the site and comes back they will still be logged in. This session variable is used extensively to refer to the user by name, in user_details.php and pending_requests.php
Other features, such as persistence of surrendered animals or adoption requests, are implemented via database as described above.

h2. Create, Modify, Delete Pages

All changes made by users and admins persist across browser restarts and logins:

* Authenticated users can surrender their animal, which creates an entry in the Surrenders Table and stores an image in _img/surrenders_. See *surrender.php*
* Authenticated users can request an adoption, which creates an entry in the Adoptions Table. It also modifies the animal's entry in the wishlist area to show that the adoption has been requested and to disallow repeated requests by removing the adopt button. See *adopt.php*
* Authenticated users can modify their stored passwords and email addresses via *user_details.php* (User Details from menu bar by clicking on username)
* Administrative users have the most power, and are able to make the same insertions and modifications to content as users. In addition, they can make the following modifications and deletions to the site's content:
** Inserting animals into the Animals table, by confirming a surrender from a user. By clicking the confirm button, they are moving the animal from Surrenders to Animals, and the animal's picture from img/surrenders to img/animals, renaming as required.
** Deleting animals from the Animals table, by confirming an adoption request from a user. This will cause the animal to be removed from the Animals table, which cascade deletes all entries in the Adoptions table containing this animal. 
** Admin can also delete animals from the Surrenders table by denying a surrender. The animals entry will be deleted and so will it's img in img/surrenders.

See database classes for methods used to achieve these modifications on the back-end.

h2. Contact Us pages

There are two different types of contact pages: the *_e-mail us_* page and the _*cruelty*_ complaint page.  Within the confines of these particular pages, users will be allowed a chance to submit an inquiry email, even if they aren't registered or logged onto the website. 

h4.  E-mail us 

The user will be required to fill in their name, their e-mail address and select a reason for contact.  If the user does not specify a specific reason, general will be the default reason.  The user will then be able to explain their inquiry in the TinyMCE where they can format the text to their liking.  If the user tries to submit the for without filling out all of the fields, a warning will pop up to let them know which field is missing.  The form will not submit until all of the fields have been filled out.  Once the user submits the form, they will be redirected to the confirmation page which prompts them that their message has been sent.

When the user submits the form, the values entered in the fields will get posted to  contact_handler.php.  The handler will extract the values from the POST array and save them in local variables.  The message from the TinyMCE field will be stripped of all html tags and convert certain html into their respective symbols.  The handler then calls the mail function to send an e-mail with the information passed from the e-mail us form.

h4.  Cruelty complaint

The user will be required to fill in their name, their phone number and their e-mail address.  The page has a disclaimer at the bottom stating that their information will remain confidential.  The user will also need to enter the name of the person involved as well as their address.  The user can then explain what the complaint is in the TinyMCE where they can format their text to their liking.  If the user tries to submit the for without filling out all of the fields, a warning will pop up to let them know which field is missing.  The form will not submit until all of the fields have been filled out.  Once the user submits the form, they will be redirected to the confirmation page which prompts them that their message has been sent.

When the user submits the form, the values entered in the fields will get posted to  cruelty_handler.php.  The handler will extract the values from the POST array and save them in local variables.  The message from the TinyMCE field will be stripped of all html tags and convert certain html into their respective symbols.  The handler then calls the mail function to send an e-mail with the information passed from the e-mail us form.

h2. Things we would do if we had more time

* Pagination of the adoptable animals, so that not all of the animals are shown at once.
* Removing animals from the wishlist if they are no longer adoptable. (Since the wishlist is stored in cookies, they persist after database deletion)
* There is a bug in the bootstrap menu, whereby when it is collapsed, some menu items go out of bounds when the window real estate is at a certain size.
* Repopulation of contact and surrender forms.

h2. Design guides

h3. Main Menu Page

* Logo will be in the top left corner
* 4 buttons in the middle of the page will open a page (contact us, adopt, surrender, report cruelty)

h3. Sign in window

* Integrated into the bootstrap nav-bar
* Username and password fields
* Sign in button 
* Drop down from the nav-bar and toggle-able
* Submitting the form posts the input (which is fed into htmlspecialchars)
* The login handler processes the data and queries the database
* Only present in the nav-bar when a user is not logged in

h3. Login System

* First the login handler checks if the username exists, and if not sends the user feedback
* It then creates a UserDB object and queries the database using the password checking function.
* If the password matches our records, the user is signed in and the neccessary session variables (logged_in, logged_in_user, is_admin) are set
* Specific views of pages are loaded based on the status of the login
* Unlogged users will have very basic usage. They will not be able to surrender or adopt animals, but still will be able to browse available animals and make a wishlist
* Standard logged users will be able to adopt and surrender. There is a function located in login-tools.php used to check the session to see if a user is logged in
* If they are logged in, the navbar shows a drop down menu where their name is where they can log out and change their user details
* Pages will also load forms and buttons that unlogged users will not see
* Admin users will have more sophisticated authority. Any adopt or surrender requested by a normal user must be approved by an admin
* Using a list of approved admins stored in config.php, we check if a user is an admin at login. If so, they have a pending requests page where they can approve or deny requests.
* Code located in login_confirmation.php and login-tools.php

h3. Register Window  

* Username, email, password, password repeat
* Submit button posts the input and redirects to a message page where the registration handler is run
* There is basic format check in the html form, but the registration handler will verify the format of the data and return a feedback message
* Only present in the nav-bar when a user is not logged in
* Code is located in common.php

h3. Using session_start()

* Since we have different user-level based views containing different permissions for pages, we need to use cookie/session variables to be able to check for logged_in and admin status.
* Our common.php will be the only file to use the session_start() command. The reason for this is because it is used to create the navbar. This navbar will be loaded on everypage, so it will take care of initializin the current session on each page. The only exception is the index because there is no login necessary functionality there.
* Using start_session() on other pages would lead to errors since a session was already started and exists.

h3. Register System

* The handler will check if the required information is not empty, if it is of an appropriate length, and if it is the correct format (regex)
* Our login uses pdo objects from our database library to connect to the database, each with different permissions
* A UserDB object is created when logging/registering in a user. There will be a list of admins that is checked to load admin specific abilites
* When an admin ability is used, an AdminDB object is created to connect to the database
* Any feedback or error message is displayed on the loaded confirmation page
* First it checks to see if the user already exists
* If not, it creates a database entry with the username and a hashed version of the password
* We are using md5 hashing at the approval of Professor Preney because we could not get the salted version provided to work with our already written code and due to time constraints had to move on

h3. Login system

* a UserDB object is created and the username/password are stored in the session variable
* using the check_user_password function from the UserDB object functions, the input password is hashed,
and the database is queried for the stored hash password. If these passwords match then 
the log_in_user function is called which changed the session variable to reflect being logged in

h3.  Testing the contact us and report cruelty forms

To test these forms to your own e-mail, you'll have to go into cruelty_handler.php and/or contact_handler.php and change the e-mail in the second last line to your own!

h3. +Database Queries+

*Site must be hosted on myWeb to work!* 

1 To use database in a php file, include database.php:

<pre>
require_once('database.php'); (relative to the location of current file)
</pre>

2 Instantiate a new database user connection: (AdminDB can runQuery() which can run any query, while AnimalDB, UserDB, and Surrender have specific functions for the other tables. Use AdminDB to test stuff)

<pre>
$connection = new AdminDB; // just dont call it $DB as thats the name of a global variable in config.php
</pre>

3 Create an SQL query (string):

<pre>
$sqlStatement = "SELECT * FROM Animals WHERE name='Rocco'";
</pre>

4 Execute the query:

<pre>
$results = $connection->runQuery($sqlStatement);
</pre>

5 Do stuff with the results! (which is a 2d array. each row is a tuple, each column is an attribute) For instance:

<pre>
$firstName = $results[0]['name']
echo $firstName
</pre>

would print "Rocco" with the query from step 3. Anything you print, will be the "this.responseText" to the AJAX request in the next section.

h3. +Making AJAX requests+

Inside of your javascript function that is called when you need stuff from server (database probably):

1 Create an httpRequest object:

<pre>
var xhttp = new XMLHttpRequest();
</pre>
    
2 Define the event handler for the object, that is called when response is received (this is the asynchronous part!):

<pre>
xhttp.onreadystatechange = function(){
    // if request finished, and everything OK
    if (this.readyState == 4 && this.status == 200){
        // Do whatever you want in here (access response through this.responseText)
        // e.g:
        document.getElementById("animalBox").innerHTML = this.responseText;
    }
}
</pre> 
 
3 Create a list of parameters, that will be used in POST (most likely gotten from page that uses the javascript), for example:

<pre>
var species = document.getElementById("speciesFormField").value; // say speciesFormField is the id of an input field
                                                                     // which contains "cat" as the value currently
var parameters = "species='" + species + "'&age='6'";   // concatenate (species='cat'&age='6')
</pre>

4 Send the request to your PHP handler script:

<pre>
xhttp.open("POST", "resources/lib/filter_handler.php", true);                // replace the filter_handler.php url with your PHP script, relative
xhttp.setRequestHeader("Content-type", "application/x-www-form-urlencoded"); // include this or getting $_POST wont work!
xhttp.send(parameters);                                                      // send request to PHP script with parameters
</pre>

5. In your PHP handler script, access the variables and do stuff with them (like connecting to database and making queries with them, see above section)

<pre>
$species = $_POST[species];

if (strcmp($species, 'cat') == 0)
   echo "Meow";

$sqlStatement = "SELECT * FROM Animals WHERE species=" . $species . ";" ;
// run like in querying the database section, this will return all cats, print or echo and your javascript will receive it as the responseText!
</pre>

h2. Some Debugging Tips

For database and ajax requests, I found the most useful debugging tools were
* using console.log() statements everywhere for javascript (have console open in developer tools),
* using print_r($_POST) in PHP to check that POST requests are happening properly,
* echoing your sql statements before sending them to make sure they are properly formed if you built them from variables also saves a headache,
* giving ids to the form fields (in your html) that match the database fields exactly, it makes it a ton easier to form queries!
* when nothing is showing on the page, check the apache logs