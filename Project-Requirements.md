# Glossary

* **System:** The software that can be used via the web.
* **User:** A registered user of the system that has logged in. A user can be a Master, Instructor, Trainee, ToyOwner. 
* **Master:** A registered user who is admin of the system.
* **Instructor:** A registered user who wants to use NinjaCoders' system to give education to children. 
* **Trainee:** A registered user who wants to take education.
* **ToyUser:** A registered user who owns the Koditto(Ninjacoders-toys).
* **Course:** A course which can be in many types such as Game-Course, Video-Course, AdditionClass-Course.
* **Lecture:** A part of the course which is given by NinjaCoders.
* **Comment:** Trainee and master response to lecture, or other previous comments..
* **Question:** A question which is created for the course only.
* **Answer:** An answer which is created for the specific question.
* **Video:**  A recording of moving pictures and sound, especially as a digital file, DVD, etc. 

##  1. Functional Requirements
 * 1.1. User Requirements
     * 1.1.1. Sign-up and Login
        * 1.1.1.1. Children who want to be a member of website shall be able to create new account by providing their username, e-mail and password.
        * 1.1.1.2. Children coming from our educations shall be able to create new account by providing their username, e-mail, password and the given code.
        * 1.1.1.3. Children forgetting their passwords or usernames should be able to learn their passwords and usernames via their e-mail addresses.

     * 1.1.2. Trainee requirements
        * 1.1.2.1 Every trainee should be able to access their predefined courses.
        * 1.1.2.2 Every trainee should be able to comment the lectures.
        * 1.1.2.3 Every trainee should be able to ask a question in the course.
        * 1.1.2.4 Every trainee should be able to view their level on their registered courses.
        * 1.1.2.5 Every trainee should be able to view and edit their personal page.

     * 1.1.3. Instructor requirements
        * 1.1.3.1 Every instructor should be able to access their predefined courses.
        * 1.1.3.2 Every instructor should be able to view educator course materials.
        * 1.1.3.3 Every instructor should be able to ask a question in the course's educator area.
        * 1.1.3.4 Every instructor should be able to create code for 10 trainee.
        * 1.1.3.5 Every instructor should be able to view and edit their personal page.

    * 1.1.4. ToyUser requirements (Not in version 1)
        * 1.1.4.1 Every ToyUser should be able to access toy page and toy course.
        * 1.1.4.2 Every ToyUser should be able to view and edit their personal page.

    * 1.1.5. Master requirements 
        * 1.1.5.1 Every master should be able to access all courses.
        * 1.1.5.2 Every master should be able to create code for trainee, toyUser and educator
        * 1.1.5.3 Every master should be able to answer the questions.
        * 1.1.5.4 Every master should be able to comment the lectures.
        * 1.1.5.5 Every master should be able to view and edit their personal page.
 

* 1.2 Course Requirements
    * 1.2.1 Courses should be able to have the at least one lecture.
    * 1.2.2 Courses should be able to have question and answers page.
    * 1.2.3 Courses should be able to have course description and educator course description for trainees and educators.

* 1.3 Lecture Requirements
    * 1.3.1 Lecture should be able to have a video, lecture description, educator lecture description and comments.
    
* 1.4 Comment Requirements
    * 1.4.1 Comment shall have text, date, user and lecture or comment 

* 1.5 Game Requirements (Not in version 1)


## Non-Functional Requirements
Non-functional Requirements
 * 1. Availability
   * 1.1 The system should have a Web application which supports the latest version of Chrome (currently 61.0.3163).

 * 2. Security
   * 2.1. The system should protect user information and passwords in the database via SHA-256 encryption.
   * 2.2 The system shall be able to support Hypertext Transfer Protocol.

 * 3. Reliability and Back-ups
   * 3.1. The system shall be able to recover itself to its last known status after a crash within 5 minutes of coming online.
   * 3.2. The system shall do weekly full back-ups, and daily differential back-ups.
   * 3.3. The system shall support up to ?? simultaneous users.
 
 * 4. Performance
   * 4.1. The system shall respond to users in at most 5 seconds.
 
 * 5. Maintainability
   * 5.1. The system shall support previous version for 6 months.

 * 6. Database
   * 6.1. The database system shall have administrators.




