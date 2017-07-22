**PROJECT DESCRIPTION** <br /> <br/>
**_Problem Statement –_** <br />
There are numerous times in life when we have no work to do. We feel bored and look for something exciting or pleasing to happen. What if one wants to do a peculiar thing like attending a local Music Jam, going to a technical seminar, or may be something extremely different from the mundane chores like Sky Diving, Bungee Jumping, Spiritual gathering etc. Also, what if one wants to share some story of an amazing experience? <br /> <br />
**_Proposed Solution –_** <br />
This Web App will let end users to look for events happening nearby (or away, depending on their location choices). They can choose any event and RSVP it to the event organizers. Users can also share stories of their experience(s) of any event (with photos) to let people know about it. This App will allow Event Organizers to organize events, either free or for a nominal charge. Users can follow a particular Event Organizer or Domain and can add the events to their wish-list as well. They can also like or comment on stories. <br /><br />
**_Domain Objects –_** <br />
Events, Stories, Wish-List <br /> <br />

**_Human Users –_** <br />
Event Organizer – one who organizes events<br />
User – one who looks for events in some domain like traveling, music etc.<br />
Story Teller – one who shares a story of experience<br />
Admin – administrates the working of events, event organizer and end-users (user and story-teller)<br /><br />

_**User Goals –**_ <br />
_Event Organizer_: Following are the goals -
* Create events
* Set a limit for number of attendees
* Set a price of ticket for event

_User_: Following are the goals -
* Set preferred location
* Look for events in that location
* Follow event organizer(s) or domain(s) or users
* Like/comment on shared stories
* Share their own stories

_Story-teller_: Following are the goals –
* Share story of their experience
* Share photos
* Comment, Like or share other stories

_Admin_: Following are the goals –
* Create/Update viewable content
* Delete reported users, event organizers, stories
* Add/Delete app content<br /> <br />

_**Relationships –**_<br />
1. _Event Organizer (EO)_:
* Relationship with other users – EO can see stories from user(s) about their event. They can also like, comment and share the stories.
* Relationship with other domains – EO can see which user have their event in wishlist. They can also view events from other EOs.
2. _User_:
* Relationship with other users – User can follow EO or domains. User can like, comment or share the posted stories by Story-Tellers
* Relationship with other domains – User can RSVP/wishlist an event. User can see the shared stories in their news feed.
3. _Story-Teller_:
* Relationship with other users – 
Story-Teller can write story on event by EOs.They can like, comment or share the posted stories.
* Relationship with other domains –
Story-Teller can share story about an event. Story-Teller can see the shared stories in their news feed. <br /> <br />

**_Domain-Domain Relationship -_**
* _Events:_ <br />Relationship with _Stories_ – Each event can have multiple shared stories.<br /> Relationship with _Wish-List_ -  Each event can be in many wishlists.

* _Stories:_ <br />Relationship with _Events_ – Stories can be about any event or experience. Stories can have photos of events. 

* _Wish-List:_ <br />Relationship with _Events_: Wish-list can contain as many events as possible. 

