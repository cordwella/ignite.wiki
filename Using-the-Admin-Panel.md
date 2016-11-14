Once IGNITE is installed on your server you can access a web admin page to allow you to manage users, houses and markers as well as generating zip files of QR codes.

To access it go to http://{SERVER IP}/adminlogin in your web browser. The username and password is the ADMIN_UNAME and ADMIN_PWORD set up in application.cfg. Make sure that the password you have set up here is strong.

The admin panel was built using [Flask-Admin](http://examples.flask-admin.org/).

## Basic use of the panel
![the main admin panel page](https://cloud.githubusercontent.com/assets/10441829/20209744/d84d78d0-a85a-11e6-9a3f-0cd3dca318d7.png)

The main page of the admin panel looks like this. Each of the tabs up the top will allow you to modify a information in the different database tables.

The default page for each table is a list of the entries in the table, you can select each entry to edit or delete. Up near the top there will be an button to create a new entry for that table. The necessary details for each are below.

## Adding and managing houses
![screenshot showing the house add page](https://cloud.githubusercontent.com/assets/10441829/20208459/34b9b0dc-a853-11e6-83ba-17a2d00ed1c7.png)

Houses will probably be the first thing you want to add as all users and most of your markers will need to have a house associated with them.

Name, Description and Captain will all show up on the House page. As will the image uploaded under 'file'. This could be a logo or an image of the house captain. Color is a hexadecimal color value __without__ the hash in front of it, e.g. 'ff0000' for red. The color is used in styling the text related to the house as well as showing up on the graph of points over time.
 
## Adding Markers
![list page for markers](https://cloud.githubusercontent.com/assets/10441829/20285664/02b0d61a-ab28-11e6-9471-1e0b735187b2.png) 
Markers are the database entry for the QR codes that players scan.

A marker can have a house, but this is optional. If a user scans a marker with the same house as them it it worth double points.  
The marker name will be displayed on the marker page, and also on the printed QR code if you use the [IGNITE GIMP script](https://github.com/cordwella/ignite-gimp).  
Point value is the number of points a user will get for scanning that marker (before doubling).

In current use defines whether or not a user is able to scan the marker, and is hidden defines whether it displays on the torch repository. 'Is hidden' may be useful for special markers, especially if they are worth more points than normal.

These two properties are attached to mass edit functions so that you can change large groups (or all of the markers) at once. The mass edit ability is especially useful for the start and end of your IGNITE event when you want people to no longer be able scan more codes.

Batch and location are administrative markings, only visible from the admin page. They allow you to track when and where you have placed the codes for later tracking. There is also a plan to allow QR code generation to generate a zip only for a specific location or batch but this has not yet been implemented.

### Generating QR Codes
Once the QR codes are added to the database you can generate and download a zip file full of QR codes that will link to your site. Hidden markers and markers that are not marked for current use will still be included in this file so it it best to know which set of ID numbers you are going to print out.

## Adding Users
It is not advisable to add users, as users can create their login on the main website, however it is possible.   
It is important to note that the pwhash is not the same as the password the user will give (it is a 'hash' of it), so if you do set up the user from here you must get them to reset their password on the main site before using their account. The link to this is available on the login page of the website.  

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
