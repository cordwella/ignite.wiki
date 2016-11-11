Once IGNITE is installed on your server you can access a web admin page to allow you to manage users, houses and markers as well as generating zip files of QR codes.

To access it go to http://{SERVER IP}/adminlogin in your web browser. The username and password is the ADMIN_UNAME and ADMIN_PWORD set up in application.cfg. Make sure that the password you have set up here is strong.

The admin panel was built using [Flask-Admin](http://examples.flask-admin.org/).

## Basic use of the panel
![the main admin panel page](https://cloud.githubusercontent.com/assets/10441829/20209744/d84d78d0-a85a-11e6-9a3f-0cd3dca318d7.png)


## Adding and managing houses
![screenshot showing the house add page](https://cloud.githubusercontent.com/assets/10441829/20208459/34b9b0dc-a853-11e6-83ba-17a2d00ed1c7.png)

Houses will probably be the first thing you want to add as all users and most of your markers will need to have a house associated with them.

Name, Description and Captain will all show up on the House page. As will the image uploaded under 'file'. This could be a logo or an image of the house captain. Color is a hexadecimal color value __without__ the hash in front of it, e.g. 'ff0000' for red. The color is used in styling the text related to the house as well as showing up on the graph of points over time.
 
## Adding Markers

#### Batch and Location

### Mass editing markers

### Generating QR Codes

## Adding Users
It is not advisable to add users, as users can create their login on the main, website however it is possible.   
It is important to note that the pwhash is not the same as the password the user will give, so if you do set up the user from here you must get them to reset their password on the main site before using their account. The link to this is available on the login page of the website.  


## Adding pages
Pages are HTML documents that you can add as a way of customizing the site to give instructions on your version of IGNITE or add a bit of story to your version. When they are added they will automatically show up as a link on the main navigation bar on the site.  
Title is the title that will show up at the top of the page, as well as on the navigation bar.  
Route is the address for the page. Please keep this to lower-case letters and numbers if possible.  
Content is the HTML content of the page. This is a maximum of 12000 characters long, and is directly displayed on the site.   

There are also two options about how the content displays.  
If custom layout is selected this page will not display the navigation bar or inherit styles from the rest of the site.
If no wrap is selected it will display the navigation bar etc, but not properly integrate it into the design of the page. This is useful if you want to do anything really fancy with the page, such as custom scrolling.  
By default the wrap displays content in the centre of the page like so:

![screenshot of a test page](https://cloud.githubusercontent.com/assets/10441829/20210481/b2df9bd8-a85e-11e6-9603-c0d26c11e985.png)

The creation page for this page:  
![IGNITE page creation](https://cloud.githubusercontent.com/assets/10441829/20210515/df8e4efe-a85e-11e6-94e1-412fd65b9887.png)

Text from [Lorem Ipsum Generator](http://www.lipsum.com/).
