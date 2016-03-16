# Summary #

This project is about creating a learning space for learners and teachers. It aims to be an engaging platform that motivates critical thinking and helps people move towards a better understanding new concepts.

This platform will enable teachers or in this context, people who wish to share their knowledge about a particular subject, to create material that exposes students to new concepts and encourage research & exploration.

Since semantic tagging - possibly file system - will be used, a person may search a topic of his/her interest using keywords related to the subject. Also we place great importance on the quality of a feedback system as it provides information and observations about a performance, a paper or in our case content of a topic. Teachers may provide feedback to learners and vice versa, so that the users of our project can improve in the future.

% # Background #

# Glossary #

* **Guest:** An individual who can only access a limited part of the website.
* **User:** Anyone who interacts with the website.
* **Register:** Providing a unique e-mail address(that was not used during a prior registration operation) and setting a password, thus creating an e-mail--password pair for the system. Then being recognized as a registered user.
* **Log in:** Providing an e-mail address -- password pair that was used during a registration operation, in order to be able to access and interact with a bigger part of the website than a guest.
* **Teacher:** A registered user who has authorization to create new content.
* **Student:** A registered user who is not a teacher (who has no authorization to create and/or update content), who can interact with the content provided by teachers.
* **Follower(of some teacher(s) ):** Registered users who are notified by e-mail when a particular teacher or a group of teachers create or update content.
* **Topic:** A content that is created by a teacher. Topics may contain text, images, videos etc. 
* **Rate:** Assigning a positive integer value to a topic, comment or a user as a feedback for the contributions it/he/she had made to the system.
* **Rating(of a user/topic/comment):** The avarage of all the numbers that were assigned(rated) to a user/topic/comment.  
* **Discussion Page:** Page associated with a topic page on which students and teachers can either comment, ask questions about the topic or discuss relevant subjects with topic.

# Requirements #

* **1.Functional Requirements**
  * **1.1   Sign Up & Account Management**
    * **1.1.1** Guests shall register/log in with an e-mail & password, or with their Facebook account.
    * **1.1.2** Users shall reset their password if necessary.   
    * **1.1.3** Users shall set a profile photo. 
    * **1.1.5** Users shall have a user type(student or teacher).
    * **1.1.6** Users shall have a profile page where basic information and activity are written.
    * **1.1.7** Users shall deactivate their account.
    * **1.1.8** The system shall protect profile information of users.


  * **1.2   User Profile Pages**
    * **1.2.1** Users shall choose ‘student’ user type to explore the inventory.
       * **1.2.1.1** Students shall see their ratings, followed topics and questions on their profile pages. 
       * **1.2.1.2** Students shall follow topics and questions. 
          * **1.2.1.2.1** The system shall notify teacher whose content is being followed. 
       * **1.2.1.3** Students shall take exams created by teachers.
          * **1.2.1.3.1** The system shall change a user’s rating.
          * **1.2.1.3.2** Students shall take the same exam more than once. 
             * **1.2.1.3.2.1** The system shall accept the results of last attempt. 
       * **1.2.1.4** Students shall rate topics and questions.
          * **1.2.1.4.1** The system shall sort topics and questions in order by rating.
       * **1.2.1.5** Students shall see the notifications on activity section.
          * **1.2.1.5.1** The system shall inform when followed content is updated.
       * **1.2.1.6** Students shall explore other profile pages or topics & questions from search bar.
    * **1.2.2** Users shall choose ‘teacher’ user type to create inventory.
       * **1.2.2.1** Teachers shall reward a student to be a teacher.
          * **1.2.2.1.1** The system shall change type of users if requirements are provided.
       * **1.2.2.2** Teachers shall have a rating based on the contribution. 
       * **1.2.2.3** Teachers shall create topics, questions and exams.
          * **1.2.2.3.1** The system shall require tags for created content.
       * **1.2.2.4** Teachers shall see followers list and rating of contents they created. 
       * **1.2.2.5** Teachers shall search other topics & questions.


  * **1.3   Topics**
    (Her topicte discussion page, glossary page, referans page olmalı - Ratingleri olmalı)
    * **1.3.1 Searching Page**
       * **1.3.1.1** Users shall be able to search topics within tags or name of topic.
       * **1.3.1.2** Users shall be able to filter searched Topics
          * **1.3.1.2.1** Users shall be able to filter by Teacher
          * **1.3.1.2.2** Users shall be able to filter within a time duration
          * **1.3.1.2.3** Users shall be able to filter by Rating
    * **1.3.2 Discussion Page**
      * **1.3.2.1** Students shall be able to ask questions about topic 
      * **1.3.2.2** Teachers shall be able to answer the questions
      * **1.3.2.3** Users shall be able to rate questions
          * **1.3.2.3.1** Top scored questions should be placed at the Sidebar
    * **1.3.3 Glossary Page**
      * **1.3.3.1** Teacher shall be able to edit a Glossary Page of the topic
      * **1.3.3.2** Teacher shall be able to link the words in the lecture with Glossary Page
         * **1.3.3.2.1** Users should see a hover-box from Glossary 
    * **1.3.4 Reference Page**
      * **1.3.4.1** References from teacher should collected together in a page
      * **1.3.4.2** Teacher shall be able to add some extra content about the topic to the page
    * **1.3.5 Ratings**
      * **1.3.5.1** Users shall be able rate the topics that they are following.
        * **1.3.5.1.1** Users shall rate a topic once.
      * **1.3.5.2** If the users follow a topic, they shall be able to rate its instructor.
        * **1.3.5.1.1** Users shall rate an instructor once.
      * **1.3.5.3** Users shall be able to change their previous rate on a topic or an instructor.

  * **1.4   Connection & Feedback**
    * **1.4.1** Users shall receive the notifications through email.  
    * **1.4.2** Users shall be able to follow instructors.
      * **1.4.2.1** When an instructor opens a new topic, his/her followers shall receive notification.
      * **1.4.2.2** Users shall be able to unfollow intructors.
    * **1.4.3** When a new content is added to a topic page, users shall receive notification if they are following this topic.
    * **1.4.4** Users shall be able to send messages to other users. 
    * **1.4.5** When the test results of a topic are announced, users shall receive notification, if they took the test. 

  * **1.5   Searching & Tagging**
    * **1.5.1** Searching and tagging system shall provide semantic tagging.
    * **1.5.2** Users shall be able to search the topics according to their name, tags, and instructors.
    * **1.5.3** Users shall be able to filter the topics according to their name, tags, instructors, and ratings.
    * **1.5.4** Only the creator of a topic shall add a tag to his/her topic. 
    * **1.5.5** Users shall be able to add or delete the tags that they assign on the topics that they create.
    * **1.5.6** Each topic shall hold limited number of tags.
    * **1.5.7** Users should be able to report the irrelevant tags to the system. 

  * **1.6   Recommendation**
    * **1.6.1**	When users search, related materials shall be recommended by the system.
       * **1.6.1.1** The system shall record users' history search.
       * **1.6.1.2** The system shall notify related instructors when some certain topic is searched more than 1000 times. 
    * **1.6.2**	Users shall be able to filter recommendations.
       * **1.6.2.1** Users shall have recommendation settings.
       * **1.6.2.2** Users shall be notified when their recommendation settings are changed by the system.
    * **1.6.3** Desired topics shall be recommended to instructors according to the amount of users that desire it.
       * **1.6.3.1** Instructors shall be able to see the most common keywords used in searching of related topics.
       * **1.6.3.2** Instructors shall be able to create surveys.
       * **1.6.3.3** Users shall be able to chat with instructors without enrolling to the class.
    * **1.6.4** Instructors shall be able to recommend materials anonymously to their students.
       * **1.6.4.1** Instructors shall be able to see enrolled students profiles.
       * **1.6.4.2** Instructors shall be able to see students' history search.
       * **1.6.4.3** Instructors shall be able to notified when their topics are searched.
          * **1.6.4.3.1** Instructors shall be able to see how many times each of their topics is searched.
       * **1.6.4.4** Instructors shall be able to see what classes that students have enrolled are
    * **1.6.5** Students shall be able to restrict recommendations to their instructors.
    * **1.6.6** Instructors shall be able to request to be shown on the first page of search.

  * **1.7 Home Page**
    * **1.7.1**	Home page should have two sidebars; the left as Categories and the Right as Hot Topics.
      * **1.7.1.1**  Categories should have general Tags of the Topics and Teachers section
        * **1.7.1.1.1** Users shall be able to see a list of Topics at that category by clicking on.
        * **1.7.1.1.2**  Categories should have a teachers section
          * **1.7.1.1.2.1** Users shall be able to see a list of Teachers with information of them
            * **1.7.1.1.2.1.1** The list of teachers should be grouped by Teachers profession
            * **1.7.1.1.2.1.2** The list of teachers should be ordered by ratings 
      * **1.7.1.2**  Hot topics sidebar should consist of the top 5 or 10 topics.
        * **1.7.1.2.1** The sidebar should be divided into some parts
          * **1.7.1.2.1.1** Users should be able to see general hot topics
          * **1.7.1.2.1.2** Users should be able to see hot topics about a category.
          * **1.7.1.2.1.3** Users should be able to reach the topics page by clicking on.      
    * **1.7.2**  Home page should have a searching text box and a search button.
      * **1.7.2.1** Search button should send the User to topics search page
      * **1.7.2.2** User shall be able to see recommended words after 3 character
    * **1.7.3**  User should be able to see random topics with images but grouped by categories in the Home page.
    * **1.7.4**  Home page should have profile summary section for registered users.
      * **1.7.4.1** Users shall be able to see a summary of their profile.
        * **1.7.4.1.1** Users shall be able to see their point.
        * **1.7.4.1.2** Users shall be able to see recommended topics.
        * **1.7.4.1.3** Users shall be able to see a short history.
          * **1.7.4.1.3.1** Users shall be able to see last seen topic.
          * **1.7.4.1.3.2** Users shall be able to see last taken exam.
    * **1.7.5**  Home page should have contact information section.
    * **1.7.6**  Home page should have social links section
      * **1.7.6.1** Users shall be able to reach social pages of the site by clicking on.

* **2.  Non- Functional Requirements**
  * **2.1 Availability**
    * **2.1.1** Multiple language options shall be available.
    * **2.1.2** Search history up to a month shall be available.
    * **2.1.3** Mobile and web version shall be available.
  * **2.2 Security and Reliability**
    * **2.2.1** Users shall be able to set their privacy settings.
    * **2.2.2** Users shall be able to make their profiles invisible by others.
  * **2.3 Usability**
    * **2.3.1** Help and ask option shall be done.
    * **2.3.2** Students shall be able to chat online with instructors.
  * **2.4 Language**
    * **2.3.1** The Common Language should be English
    * **2.3.2** The Characters Used should be English characters