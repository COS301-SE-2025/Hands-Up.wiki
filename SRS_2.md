# Introduction
Imagine you are in a busy shopping centre and someone tries to get your attention — not with words, but through a series of hand gestures. You watch, trying to decipher the movements, but remain unsure. Gradually, you recognize it as sign language and find yourself wishing you understood, even just a little. You wish there were a way to translate their gestures. As TMKDT, we aim to turn those wishes into reality with Hands UP. A powerful application to help you — one sign at a time!

Hands UP is an innovative application that bridges the communication gap between signers and non-signers. Using advanced AI technology, the application detects and translates sign language in real-time through the device's camera, converting signs into both text and spoken language without significant delays. Beyond translation, it also serves as an interactive learning platform with structured lessons and immediate feedback on signing accuracy.

--- 

# Domain Model 
<img src="Images/Domain_Model_2.png" alt="Domain Model" width="800"/>

---

# User Stories
>_Note: A **user** refers to anyone using the application, while a **learner** specifically refers to someone who has created an account._

| **User Story** | **Acceptance Criteria** | **Definition of Done** |
|--------------------------|--------------------------|--------------------------|
|<u>Registration</u><br>As a user,<br>I want to create an account with my name, username, email and password<br>So that I can access the sign language learning curriculum | - All input fields are required<br>- Email address is validated for correct format<br>- Password must be at least 8 characters and include a special character<br>- Duplicate usernames and emails are not allowed<br>- Terms and Conditions are accepted | My account has been created successfully and I am automatically logged in and redirected to the learning homepage. |
|<u>Login</u><br>As a learner,<br>I want to login into my account using my email and password<br>So that I can continue with the sign language learning curriculum | - All input fields are required<br>- User is authenticated against stored credentials<br>- Appropriate error message is shown for invalid login attempts | I have successfully logged in and automatically redirected to the learning homepage. |
|<u>Forgot Password</u><br>As a learner,<br>I want to reset my password via a link sent to my email<br>So that I can regain access to my account if I have forgotten my password | - A reset link is sent to the email address if it exists<br>- Link redirects to a secure page to set a new password<br>- User receives confirmation of password change | My password is updated and I can now log in with the new credentials. |
|<u>Manage Profile</u><br>As a learner,<br>I want to update my name, username, email and password<br>So that my account information remains valid and up to date | - All fields are editable<br>- Input is validated before saving<br>- Confirmation message is shown before updating | My changes are saved and I can see the updated details. |
|<u>Learning Curriculum</u><br>As a learner,<br>I want to have a structured learning plan<br>So that I can learn more effectively |- There is a clear, well-organized curriculum in place<br>- Lessons are mapped to specific goals and topics<br>- Users can view their position in the learning path |I can view a clear, structured curriculum that guides me from basic to advanced topics. |
|<u>Skill Adaptation</u><br>As a learner,<br>I want the application to adapt to my level of signing experience<br>So that I can learn at a comfortable pace and skip content I already know |- Learners are required to take a placement test to indicate their signing experience<br>- If the learner is a beginner, the placement test is not required and the learner is placed at the start of the curriculum<br>- If the learner has prior knowledge, lessons covering already known content are skipped<br>- After placement, learners must follow the structured curriculum from their assigned level onward without skipping future lessons |I start learning from a level that suits me, without wasting time on things I already know. |
|<u>Learning Progress</u><br>As a learner,<br>I want to view my achievements, day streak and total XP<br>So that I can track my progress and stay motivated | - Achievements, day streak and total XP are displayed<br>- Data is updated after a task is completed | I am able to view my learning progress. |
|<u>Feedback</u><br>As a learner,<br>I want to receive feedback on my signing accuracy and improvements I can make<br>So that I can sign more accurately |- Feedback must be valid and specific to the current learning scenario<br>- Feedback must be provided immediately<br>- User must understand what mistake was made and how to correct it<br>- Suggestions must include correct gestures and movements |The system provides accurate and timely feedback when I perform a sign, clearly explaining what was wrong, why it was incorrect and how to fix it. |
|<u>Reminders</u><br>As a learner,<br>I want to receive reminders to continue learning<br> So that I can maintain my streak and stay motivated |- Learner receives daily or scheduled reminders via notifications<br>- Notifications can be turned off |I receive friendly reminders to continue learning and maintain my daily streak. |
|<u>Review Lessons</u><br>As a learner,<br>I want to review lessons that I have completed<br>So that I can revise what I have already learnt |- There is a dedicated and easily accessible review page<br>- Review content is quick, focused and does not affect lesson progress |I can quickly find specific content I want to revise without going through the full lessons again. |
|<u>Camera Input for Translation</u><br>As a user,<br>I want to input signs using my device's camera<br>So that it can be translated into spoken and written language in real time | - Camera access is granted and working<br>- Signs are detected and captured | I have successfully entered a sign via the camera for translation. |
|<u>Upload Input</u><br>As a user,<br>I want to upload images and videos from my device<br>So that they can be translated into spoken and written language in real time | - User has uploaded a supported file format | The media I have chosen has been successfully uploaded and is now being processed. 
|<u>Translate Letters</u><br>As a user,<br>I want to sign individual letters<br>So that they can be translated into spoken and written language in real time | - System recognises the individual signed letters from the input<br>- Signs are translated accurately<br>- Signs are translated in real time<br>- Translated signs are output as text and audio<br>- Letters appear in the correct order if multiple are signed | The letters I have signed are accurately translated and displayed immediately. |
|<u>Translate Phrases</u><br>As a user,<br>I want to sign short and commonly used phrases<br>So that they can be translated into spoken and written language in real time | - System recognises the signs from the input<br>- Signs are translated accurately<br>- Signs are translated in real time<br>- Translated signs are output as text and audio<br>- Output matches the intended meaning | The phrases I have signed are accurately translated and displayed immediately. |
|<u>Translate Sentences</u><br>As a user,<br>I want to sign full sentences<br>So that they can be translated into spoken and written language in real time | - System recognises the signs from the input<br>- Signs are translated accurately<br>- Signs are translated in real time<br>- Translated signs are output as text and audio<br>- Output matches the intended meaning | The sentences I have signed are accurately translated and displayed immediately. |

---

# Use Case Diagram 
<img src="Images/Use_Case_2.png" alt="Use Case Diagram" width="600"/>

---

# Functional Requirements
**FR 1:** Application must allow user profile creation and customization  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 1.1:** Users must be able to create and manage a personal account  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 1.2:** Users must be able to log into their personal account  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 1.3:** Users must be able to set learning goals and preferences  

**FR 2:** Application must allow users to input visual data  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 2.1:** The system must allow users to provide visual input via device cameras  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 2.2:** The system must allow users to upload media (images/videos)  

**FR 3:** Application must be able to translate sign language  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 3.2:** Application must provide text output  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 3.3:** Application must provide audio output  

**FR 4:** Application must provide a structured curriculum  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 4.1:** There should be an overview of the entire course  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**FR 4.1.1:** The course overview must clearly indicate completed, in-progress and locked lessons  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 4.2:** Lessons should be organized progressively, from basic to advanced topics  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**FR 4.2.1:** Each lesson must unlock only after prerequisites are completed  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**FR 4.2.2:** Categories should include key areas such as fingerspelling (letters), vocabulary (phrases) and sentence construction  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**FR 4.2.3:** There must be thematic levels (e.g., greetings, food, directions) for contextual learning  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 4.3:** Each lesson should include clear objectives, interactive content and practice exercises  

**FR 5:** Application should accommodate learners of all signing experience  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 5.1:** Beginner learners should be introduced to signing at a steady pace  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 5.2:** Advanced learners should be able to skip beginner lessons  

**FR 6:** Application must support real-time feedback and correction  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 6.1:** Users must receive immediate feedback on incorrect signs  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 6.2:** Application must suggest correct hand gestures or movements  

**FR 7:** Users should see their learning progress  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 7.1:** Application should provide comprehensive progress analysis  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**FR 7.1.1:** The app must show the user's daily streak, total XP and achievements  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 7.2:** Progress should be presented in a simple, graphical manner  

**FR 8:** Application must provide a separate review section for previously learned content  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 8.1:** Review lessons must be organized by category for quick reference  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 8.2:** Review lessons must be concise and focused on reinforcement, not full re-teaching  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 8.3:** Review lessons must not affect learner progress

**FR 9:** Application should support multiple dialects of sign language  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 9.1:** Users must change their preferred dialect in settings  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 9.2:** Content, translation and feedback should adapt based on the selected dialect  

**FR 10:** Application must provide a built-in game to test sign language knowledge apart from lessons  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 10.1:** The game should include challenges  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 10.2:** Scores awarded should contribute to overall learner progress  
&nbsp;&nbsp;&nbsp;&nbsp;**FR 10.3:** Users should be able to replay the game at anytime  

---

# Architectural Requirements 

## Architectural Design Strategy 

**Design Strategy: Decomposition**<br>
<u>Justification:</u> Our system focuses on three core functionalities: real-time sign language translation, interactive learning with feedback and progress tracking. The decomposition design strategy allows us to break down these core functionalities into smaller, manageable and well-defined components. This approach enhances clarity, simplifies implementation and makes the overall system easier to test and maintain over time.

## Architectural Style
>_Note: At this stage of the project, our top two architectural style choices are Layered Architecture and Hexagonal Architecture. A final decision between the two will be made as development progresses._

**Layered Architecture**<br>
This architecture structures the system into separate layers that are each responsible for a specific concern. 
Within the Hands UP system, the *Presentation Layer* would handle the user interface, including displaying translation results and managing the sign language learning curriculum. 
The *Application Layer* would process the core logic such as handling user inputs, communicating with the AI model for real-time sign translation, and managing the lesson flow for the learning curriculum. 
The *Data Access Layer* would be responsible for storing and retrieving data, including user details and learning progress records. 

**Hexagonal Architecture**<br>
This architecture allows loosely-coupled, interchangeable components to interact with the system through ports and adapters. 
Within the Hands UP system, the *core application* would include the main logic for both the sign language translation and the learning curriculum. 
The *primary ports* would provide interfaces for handling camera input, accessing the remote AI model, managing user progress, handling session management and interacting with the user interface. 
The corresponding *adapters* would include the browser-based camera API adapter, the AI model adapter, the UI adapter, the database adapter , and the session storage adapter (for managing cookies).

## Architectural Quality Requirements
>_Note: Quality requirements are ordered from highest to lowest priority._

### Usability 

### Performance

### Availability 

### Security 

### Maintainability 

## Architectural Design and Pattern

## Architectural Constraints

### Client Requirement Constraints
1. **Progressive Web App (PWA):** Must support offline functionality and provide an app-like user experience.
2. **Real-Time Translation:** Response time must not exceed 200ms.
3. **Cross-Device Compatibility:** Accessible via all modern browsers on desktop and mobile devices.
4. **Zero Setup:** No additional installation or configuration required; the app must be usable immediately upon access.

### Deployment Constraints
1. **Budget Restriction:** Must use free-tier or open-source solutions.
2. **Cloud-First Approach:** All services must be remotely hosted.
3. **High Availability:** App must maintain at least 99% uptime.
4. **Web-Only Platform:** No native mobile apps; browser-based only.

### Technical Constraints
1. **Camera Access:** Exclusively through browser based APIs.
2. **AI/ML Model:** Must be hosted remotely.
3. **Security Compliance:** Must adhere to industry-standard security and privacy regulations.
4. **Performance:** Must support concurrent usage by multiple users without performance degradation.

---
# Technology Choices

### 1. Database
A relational, SQL database is needed to store structured data such as user details, learning curriculum, lessons, user progress and user results for each lesson. A relational database ensures data consistency through relationships and constraints, making it easier to manage and query complex data.

| PostgreSQL | MySQL | Oracle Database | 
|------------|-------|-----------------|
| <u>Pros:</u> Open source, can handle complex queries and relationships, strong ACID compliance. <br><u>Cons:</u> Slightly more setup required than MySQL. | <u>Pros:</u> Easy to setup and learn, good performance for reading data, well supported on most hosting services. <br><u>Cons:</u> Slightly weaker transaction handling compared to PostgreSQL. | <u>Pros:</u> very powerful and reliable for huge systems, ACID compliant. <br><u>Cons:</u> Expensive and requires licensing, less commonly used with Javascript. |

**Final Choice: PostgreSQL**<br>
<u>Justification:</u> Handles structured and relational data very well, which fits the basic need. It has strong ACID compliance to ensure that all data stays consistent and reliable. Integrates easily with Node.js and Python, making data access and management smooth. It is widely supported by various hosting platforms, which makes deployment, scaling, and maintenance easier in the long run. 

### 2. AI Model 
The AI model takes in images and videos of sign language and processes them to recognise the signs being shown. It then translates these signs into text. The model should be accurate, efficient and scalable to allow multiple sign languages.

| Javascript | Java | Python |
|------------|------|--------|
| <u>Pros:</u> Runs directly in the browser, models can run on any device, useful for real-time AI models. <br><u>Cons:</u> Not suitable for high-performance or complex AI models involving heavy image/video processing. | <u>Pros:</u> Good for large scale systems. <br><u>Cons:</u> Limited AI/ML libraries for computer vision. | <u>Pros:</u> Best AI/ML support for computer vision and deep learning, offers a wide range of libraries for image/video processing, simplifies model training and testing. <br><u>Cons:</u> Slower runtime. |

**Final Choice: Python**<br>
<u>Justification</u> Offers many libraries and frameworks for training and evaluating models. Works well with TensorFlow, OpenCV and MediaPipe for data preprocessing, training, and visualisation, therefore making it easier to build a custom CNN with high accuracy.

### 3. Frontend
The frontend will be a Progressive Web App (PWA) that allows users to translate sign language to text and learn sign language. The UI should be easy to use, consistent and responsive across different devices.

| Plain HTML & CSS | React | Vue.js |
|------------------|-------|--------|
| <u>Pros:</u> full control over the app’s behaviour, lightweight and fast to load. <br><u>Cons:</u> Slower development, harder to maintain and scale. | <u>Pros:</u> Good for consistency across devices, provides UI components, supports PWAs, works well with real-time features like camera access. <br><u>Cons:</u> Code can get a bit long and complicated if not organized well. | <u>Pros:</u> Easy and fast setup, tools for managing app data, built-in PWA plugin. <br><u>Cons:</u> Does not have as many UI libraries as React, might not be to handle complex features or multiple users. |

**Final Choice: React**<br>
<u>Justification:</u> Makes building a responsive and easy-to-use app across different devices straightforward. It has lots of ready-made UI components, which helps speed up development. Support for PWAs means the app can work offline and be installed easily. Additionally, it handles real-time features like camera access well, which is important for translating sign language live.

### 4. Backend 
The backend will handle data processing, model inference and user management. The backend will translate sign language into text using the AI model, manage user profiles and progress, provide a sign language learning curriculum and retrieve translation and learning data. The backend needs to be reliable, scalable, and fast enough to process data in real-time or near real-time, ensuring smooth user interaction.

| Node.js | Python (FastAPI) | Java (Spring Boot) |
|---------|------------------|--------------------|
| <u>Pros:</u> Works well with React frontend since both use Javascript, can handle many concurrent users and real-time interactions, efficient data handling through database libraries, can call Python AI model for inference. <br><u>Cons:</u> Not ideal for local AI tasks. | <u>Pros:</u> Direct integration with Python AI model, high performance and easy API building, can handle multiple simultaneous requests. <br><u>Cons:</u> Scaling to very large user bases may require additional setup. | <u>Pros:</u> Very scalable for large systems, strong type safety and reliability, support for structured data handling and user management. <br><u>Cons:</u> integrating Python AI model requires separate services and increased overhead, more setup required than other two options. |

**Final Choice: Node.js**<br>
<u>Justification</u> Makes development and data sharing between frontend and backend easier. Handles many users and real-time interactions smoothly, which fits the need for fast and responsive user experience. Has a strong environment for building APIs and working with PostgreSQL. Since the AI model is built in Python, Node.js can easily integrate with it by calling the FastAPI service when model inference is needed, keeping the system modular and flexible for future updates.

### 5. Hosting 
The system will be hosted on a cloud platform to ensure scalability, reliability and easy access for users across different devices. Since the application is a PWA, hosting must support fast, responsive loading and allow features like offline access and real-time updates. The hosting solution should provide high availability, data security, and the ability to scale as the number of users and system complexity grows.

| AWS | Google Cloud Platform | Microsoft Azure | 
|-----|-----------------------|-----------------|
| <u>Pros:</u> Huge range of services, many data centers ensuring low latency and high availability, offers free tier. <br><u>Cons:</u> Complex to set up and learn for beginners. | <u>Pros:</u> Great integration with AL/ML tools, simple interface, strong support for containerized apps. <br><u>Cons:</u> Only offers 3 months 'free'. | <u>Pros:</u> Strong integration with Microsoft tools, wide range of services for AI, database and app hosting. <br><u>Cons:</u> Difficult to learn, expensive, not as advanced as AWS or GCP. |

**Final Choice: AWS**<br>
<u>Justification</u> Offers a wide range of reliable and scalable services that fit the app’s needs. It supports running the Python AI model, Node.js backend, and PostgreSQL database smoothly. Has a global network of data centers, which helps keep the app fast and available to users. It offers tools for security, monitoring and scaling to make managing the system easier as it grows. Although it can be complex, its flexibility and comprehensive features make it ideal for hosting the application.

---
<!-- # Deployment Model

---
# Live Deployed System

--- -->