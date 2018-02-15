# Glossary

**Community:** A number of people who share some goals, yet they have individual interests, talents, characteristics.

**System:** The whole of web and android platform on which the community interacts.

**Guest:** A person who is not a member of the community but a visitor.

**User:** A person who has an account on the community.

**Event:** A page that has a certain place and a specific time interval fields.

**Username:** A unique sequence of characters used to identify a user and allow access to the system.

**Password:** A secret sequence of characters used by users to prove their right to enter the system.

**Profile:** A number of specific information about a user.

**Tag:** A descriptive word or phrase applied to an item.

**Item:** An article, an image or basically anything a user shares on the platform.

**Annotation:** Explanatory content attached to an item.

# 1. Functional Requirements
## 1.1. User Requirements
### 1.1.1 Member User Requirements
* #### 1.1.1.1 Sign-Up
  * 1.1.1.1.1 Users shall sign up by following one of the following procedures.
    * 1.1.1.1.1.1 Users shall provide a name, surname, username, password, e-mail address.
      * 1.1.1.1.1.1.1 Users shall verify their e-mail addresses by following the steps in the
                       confirmation mail sent by the system.
      * 1.1.1.1.1.1.2 Passwords shall be no shorter than 8 characters and no longer than 20 characters.
    * 1.1.1.1.1.2 Users shall sign up using their Facebook accounts.

* #### 1.1.1.2 Login
  * 1.1.1.2.1 Users shall login using their username and password.
  * 1.1.1.2.2 Users shall login using their Facebook account.

* #### 1.1.1.3 Profile
  * 1.1.1.3.1 Users shall have profile which includes but not limited to their information bio, interests.
  * 1.1.1.3.2 Users should be able to edit their profiles.

* #### 1.1.1.4 Contribution
  * 1.1.1.4.1 Users shall be able to create items such as events and add photos and edit performing artist, location, date, price information.
  * 1.1.1.4.2 Users shall be able to subscribe to events.
  * 1.1.1.4.3 Users shall be able to share events.
  * 1.1.1.4.4 Users shall be able to comment on events and other users' profile.
  * 1.1.1.4.5 Users shall be able to mark their attendance status to the events.

* ### 1.1.1.5 Messaging
  * 1.1.1.5.1 Users shall be able to send private messages to other users.

* #### 1.1.1.6 Tagging
  * 1.1.1.6.1 Users shall be able to tag their items such as creating a tag or using an existing one.

* #### 1.1.1.7 Search
  * 1.1.1.7.1 Users should be able to search users and events semantically by means of the following services.
    * 1.1.1.7.1.1 They shall be able to make location-based filtering.
    * 1.1.1.7.1.2 They sahll be able to make tags filtering.

### 1.1.2 Guest User Requirements
* 1.1.2.1 Guest users shall be able to only view events and actions done by members.
* 1.1.2.2 Guest users shall not be able to take any other action.


## 1.2. System Requirements
* ### 1.2.1 User Interface
  * 1.2.1.1 The system should make use of functionalities defined in Section 1.1 by means of icons.

* ### 1.2.2 Content
  * 1.2.2.1 Users shall be able to have freedom to create, edit, and delete an item.
  * 1.2.2.2 Users shall be able to edit their events.

* ### 1.2.3 Recommendations
  * 1.2.3.1 Users shall be able to get recommendations for events based on their event histories.

* ### 1.2.4 Annotations
  * 1.2.4.1 Users shall be able to annotate the event information and multimedia that may have been added to an 
             event page with explanations, questions, answers, geographical references and links.

# 2. Non-Functional Requirements
