## Contents
1. [Users](https://github.com/elizawimberly/flickr_group_project/wiki/User-Stories/_edit#users)
2. [Photos](https://github.com/elizawimberly/flickr_group_project/wiki/User-Stories/_edit#photos)
3. [Albums](https://github.com/elizawimberly/flickr_group_project/wiki/User-Stories/_edit#albums)
4. [Comments](https://github.com/elizawimberly/flickr_group_project/wiki/User-Stories/_edit#comments)
5. [Tags](https://github.com/elizawimberly/flickr_group_project/wiki/User-Stories/_edit#tags)

--- 

## Users

### Sign Up

_As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form modal._

* When I'm on the `/signup` modal:
  * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form modal:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

### Log in

_As a registered and unauthorized user, I want to be able to log in to the website via a log-in form modal._

* When I'm on the `/login` modal:
  * I would like to be able to enter my email and password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the log-in form.
    * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log Out

_As a logged in user, I want to log out via an easy to find log out button on the navigation bar._

* While on any page of the site:
  * I can log out of my account and be redirected to the Flickr Splash Page.
    * So that I can easily log out to keep my information secure.

### Demo User

_As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` modals to allow me to visit the site as a guest without signing up or logging in._

* When I'm on either the `/signup` or `/login` modals:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.

---

## Photos

### Post a Photo

_As a user, I want to upload a photo._

* While on any page of the site:
  * I can click on the cloud icon on the nav bar that redirect me to an upload photo page where I can 
      input the photo url
  * Once I upload the photo data, I can add tags to the photo or add the photo to an album


### View Photos

_As a user, I want to view my photos or another user’s photos_

* When a I navigate to a user photo stream I am able to see all the photos - this can be either my own 
    photo stream, or that of another user


### View a Single Photo and related info about that Photo

_As a user, I want to view a single photo with it’s information, comments, and tags_
* When I click on a photo in a photo stream, I am redirected to a single photo page, with information about that photo, comments posted about that photo, and tags added to that photo


### Update a Photo I Have Posted

_As a user, I want to update information about a photo_

* When I am on a single photo page, and the photo belongs to me, I am able to update the name or description of the photo


### Delete a Photo I Have Posted

_As a user, I want to delete a photo I have posted_

* When I am on a Photo Detail Page, and the photo belongs to me, I am able to delete the photo by clicking a Delete My Photo button

---

## Albums

### Create an Album

_As a user, I want to create an album_
* When I am on a profile page, I can click on the link in the profile nav bar called ‘Albums’, that will redirect me to a page where I have the option to create a new album


### View an Album

_As a user, I want to view an album of photos_
* When I am on my own profile page, I can click on the link in the profile nav bar called ‘Albums’, that will redirect to a page where I can see all the albums I have created and view the photos inside them


### Update an Album

_As a user, I want to update an album that belongs to me_
* When I am on my albums page, I can see all albums that belong to me, and when I select a specific album, I am directed to the album details page. From this page I can update the album name, description, and add and delete photos


### Delete an Album

_As a user, I want to delete an album that belongs to me_
* When I am on my albums page, I can see all the albums that belong to me, and when I select a specific album, I have the option to delete that album

---

## Comments

### Post a Comment

_As a user, I want to add a comment to a photo that has been uploaded by another user_
* When a I navigate to a Photo Details Page for a photo that was uploaded by another user, I am able to add a comment in the new comment field and post that comment


### View Comments

_As a user, I want to view all comments posted to a photo_
* When I navigate to a Photo Detail Page, all of the existing comments for that photo are rendered below the photo


### Delete A Comment

_As a user, I want to delete a comment I have posted_
* When I navigate to a Photo Details Page, if a posted comment belongs to me, I am able to delete the comment

---

## Tags

### Add a Tag to a Photo

_As a user, I want to add a tag to a photo I have posted_
* When I upload a photo, I am also able to add tags to the uploaded photo


### View the Tags on a Photo

_As a user, I want to see the tags related to a photo_
* When I navigate to a Photo Details Page, I am able to see all the tags that have been added to that photo


### Delete A Tag on a Photo

_As a user, I want to delete the tags related to a photo that I posted_
* When I navigate to a Photo Detail Page of a photo that I have updated, I am to see all the tags that have been added to that photo and I have the option to delete a tag related