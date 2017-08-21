**USE CASE 1 (User to User Relation)**<br />
To test user to user relation follow these steps:<br />

1. Log-in as alice [Username: alice, Password: alice]<br />
2. Go to "Following" panel (on right in larger displays, scrolling down on smaller ones), click the view button and it will give a list of Event Organizers that Alice follows and not follows.<br />
3. Users can also see the details of Event Organizers and also they can follow/unfollow them there only.<br /><br />

OR<br /><br />
1. Log in as bob [username: bob, password: bob]<br />
2. Now similarly go to the "Followers" tab where clicking on view button will retrieve a list of end users following Bob (as Event Organizer).<br />
3. Bob can even see the details of his followers.<br />
4. Bob can also see all the stories posted by all the users.<br /><br />


**USE CASE 2 (User to Domain Relation)**<br />
To test user to domain relation follow these steps:<br />

1. Log-in as alice [Username: alice, Password: alice]<br />
2. Click on "All Events" panel and it will list down all the events. Click on "going" on any one and it will be added to the list of events under "Events Going" panel of alice's profile.<br />
3. Also user as alice can write story or share experience. <br /><br />

OR<br /><br />
1. Log in as bob [username: bob, password: bob]<br />
2. Bob can see the stories shared by the end users for the events.<br />
3. Bob can also create/delete an event and see it in under "Created Events"<br /><br />


**USE CASE 3 (Domain to Domain Relation)**<br />
To test domain to domain relation follow these steps:<br />
1. Log-in as alice [Username: alice, Password: alice]<br />
2. Alice, being logged in, can now write stories for the events that she is interested in or has attended it already.<br /><br />

OR<br /><br />
1. Log in as bob [username: bob, password: bob]<br />
2. Bob can now see all the stories written by end users for his event.<br />
3. An Event can have any number of stories but a story can be only about one event.<br /><br />


**USE CASE 4 (Profile View to Other User)**<br />
To test, follow these steps:<br />
1. Log-in as alice/bob [Username: alice, Password: alice] or [username: bob, password: bob] <br />
2. In profile, under "Following" or "Followers" panel, there is list of users with a link to information about those listed users.<br />
3. Also, the stories written by End Users is accessible to every user, be it End User or Event Organizer<br /><br /><br />

**USE CASE 5 (Search Summary through API' search functionality)**<br />
To test this test case, follow steps:<br />
1. Without logging-in, on the home page, one can seacrh for a term or zipcode or both to find events.<br />
2. A summarized list of results is displayed.<br /><br />

OR<br /><br />
1. Log in as Alice/Bob<br />
2. Go to "Search" link at the top of the profile page<br />
3. Enter name of city to get list of events in that city<br /><br />

**USE CASE 6 (Detailed Search Result)**<br />
To test this case, follow these steps:<br />
1. Go to home page of my project<br />
2. Enter name of city to get list of Top 30 places of interest in that city<br /><br />

OR<br /><br />
1. Log in as Alice/Bob<br />
2. Go to "Search" link at the top of the profile page<br />
3. Enter name of city to get list of Top 30 places of interest in that city<br /><br />


**USE CASE 7 (Admin providing CRUD services - i.e. create/read/update/delete any user)**<br />
Follow these steps to test it:<br />
1. Login as Admin [username: admin, password: admin]<br />
2. The logged in screen directly fetch all users registered with site and displays it in an unordered list.<br />
3. Admin can do as he/she likes or to be well-put, create or read or update or delete the user content.<br /><br />