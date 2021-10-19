# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
  * As a registered/authorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
        * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to 
  visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent popular games.
      * So that I can easily log out to keep my information secure.

## Events
### Create Events
* As a logged in user, I want to be able to create new Reviews.
  * When I click on the create event link:
    * I can fill out a form with all the information for my event including pictures.
      * So that I can share events and/or life accomplishments with everyone browsing this event.

### Viewing Events
* As a logged in or logged out user, I want to be able to view a selection of the most recent events created by users.
  * When I'm on the /homepage page:
    * I can view the ten (Maybe more items can be  showed by clicking on a hyperlink/button to show more Events) most recently posted 
      Events.
      * So I can read and interact with the current events of the community members.
* As a logged in or logged out user, I want to be able to view a specific Event and any pertinent information for that event by selecting said event. 
  * When I'm on the /event/:eventId  page:
    * I can view the content of the Event. (Bonus?)As well as bookmark/like the event adding it to my personal bookmarks list of events.

### Updating Events
* As a logged in user, I want to be able to edit my events by clicking an Edit button associated with the event on the "My Events" page.
  * When I'm on the /myevents page:
    * I can click "Edit" to make changes to events I have created. (Like changing the text and/or title)
      * So that I can fix any errors I make in my events or add more information to an event.

### Deleting Events
* As a logged in user, I want to be able to delete my events by clicking a Delete button associated with the event on the "My Events" page.
  * When I'm on the /myevents page:
    * I can click a delete button on each any event to permanently delete the event I have created.
      * So that when I realize I shouldn't have publicly said something, or the event is canceled for unforeseen circumstances, I can easily 
        remove it.

## Announcements
### Create Announcements
* As a logged in SuperUser, I want to be able to create new Announcements.
  * When I click on the create Announcement link:
    * I am redirected to a page where I can fill out a form with all the information for my Announcement including pictures.
      * So that I can share Announcements and/or Community accomplishments with everyone in the ChurchConnect community.

### Viewing Announcements
* As a logged in or logged out user, I want to be able to view a selection of the most recent Announcements created by a SuperUsers.
  * When I'm on the /homepage page:
    * I can view the ten (Maybe more items can be showed by clicking on a hyperlink/button to show more Announcements) most recently posted 
      Announcements.
      * So I can read and interact with the current Announcements.
* As a logged in or logged out user, I want to be able to view a specific Announcement and any pertinent information for that Announcement by 
  selecting said Announcement. 
  * When I'm on the /announcement page:
    * I can view the content of the Announcement. 
    * I can comment on an Announcement.
    * I can reply to a comment on an Announcement.

### Updating Announcement
* As a logged in SuperUser, I want to be able to edit my Announcement by clicking an Edit button associated with the event on the Announcement 
  page. (normal users cannot edit announcements)
  * When I'm on the /announcements/:announcementId page:
    * I can click "Edit" to make changes to Announcements I have created. (Like changing the text and/or title)
      * So that I can fix any errors I make in my Announcement or add more information to an Announcement.

### Deleting Announcement
* As a logged in SuperUser, I want to be able to delete my Announcements by clicking a Delete button associated with the Announcement on the 
  /announcements/:announcementId page.
  * When I'm on the /announcements/:announcementId page:
    * I can click "Delete" to permanently delete the Announcement I have created.
      * So that when I realize I shouldn't have publicly said something, or the Announcement needs to be deleted because of unforseen 
        circumstances, I can easily remove it.

## Comments
### Creating Comments
* As a logged in user, I should be able to post a comment under an announcement I choose.
  * When I'm on the /announcements/:announcementId page:
    * I can add a comment to an announcement.
      * So that I can voice my thoughts to the community about what was said.

### Viewing Comments
* As a logged in user, I should be able to view my comment under an announcement I commented on.
  * When I'm on the /announcements/:announcementId page:
    * I can view any number of posted comments for that announcement.

### Updating Comments
* As a logged in user, I want to be able to edit my comments by clicking an Edit button on my comment associated with the Announcement I commented on.
  * When I'm on the /announcements/:announcementId page:
    * I can click the "Edit" button to make changes to Comments I have added to an announcement. 

### Deleting Comments
* As a logged in user, I want to be able to delete my comment from an announcement by clicking a Delete button associated with the comment on that specific announcement.
  * When I'm on the /announcements/:announcementId page:
    * I can click "Delete" to permanently delete the comment I have posted under an announcement.
      * So that when I realize I should not have said something, I can easily remove it.


## Replies
### Creating Replies
* As a logged in user, I should be able to post a reply under a comment under an announcement I choose.
  * When I'm on the /announcements/:announcementId page:
    * I can add a reply to a posted comment.
      * So that I can voice my opinions about a comment or to simply respond to a comment.

### Viewing Replies
* As a logged in user, I should be able to view my reply/replies under a comment under an announcement I commented on.
  * When I'm on the /announcements/:announcementId page:
    * I can view any number of posted replies to comments for that announcement.

### Updating Replies
* As a logged in user, I want to be able to edit my replies by clicking an Edit button on my reply associated with the comment I replied to.
  * When I'm on the /announcements/:announcementId page:
    * I can click the "Edit" button under my reply to make changes to that reply. 

### Deleting Replies
* As a logged in user, I want to be able to delete my reply from a comment by clicking a Delete button under the reply associated with the comment on that specific announcement.
  * When I'm on the /announcements/:announcementId page:
    * I can click the "Delete" button under the reply to permanently delete the reply I have posted under a comment.
      * So that when I realize I should not have said something, I can easily remove it.

