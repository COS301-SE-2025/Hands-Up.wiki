# Introduction
Imagine you are in a busy shopping centre and someone tries to get your attention — not with words, but through a series of hand gestures. You watch, trying to decipher the movements, but remain unsure. Gradually, you recognize it as sign language and find yourself wishing you understood, even just a little. You wish there were a way to translate their gestures. As TMKDT, we aim to turn those wishes into reality with Hands UP. A powerful application to help you — one sign at a time!

Hands UP is an innovative application that bridges the communication gap between signers and non-signers. Using advanced AI technology, the application detects and translates sign language in real-time through the device's camera, converting signs into both text and spoken language without significant delays. Beyond translation, it also serves as an interactive learning platform with structured lessons and immediate feedback on signing accuracy.

# Domain Model 

# User Stories
>_Note: A **user** refers to anyone using the application, while a **learner** specifically refers to someone who has created an account._

| **User Story** | **Acceptance Criteria** | **Definition of Done** |
|--------------------------|--------------------------|--------------------------|
|<u>Registration</u><br>As a user,<br>I want to create an account with my name, username, email and password<br>So that I can access the sign language learning curriculum | - All input fields are required<br>- Email address is validated for correct format<br>- Password must be at least 8 characters<br>- Duplicate usernames and emails are not allowed | My account has been created successfully and I am automatically logged in and redirected to the learning homepage. |
|<u>Login</u><br>As a learner,<br>I want to login into my account using my email and password<br>So that I can continue with the sign language learning curriculum | - All input fields are required<br>- User is authenticated against stored credentials<br>- Appropriate error message is shown for invalid login attempts | I have successfully logged in and automatically redirected to the learning homepage. |
|<u>Forgot Password</u><br>As a learner,<br>I want to reset my password via a link sent to my email<br>So that I can regain access to my account if I have forgotten my password | - A reset link is sent to the email address if it exists<br>- Link redirects to a secure page to set a new password<br>- User receives confirmation of password change | My password is updated and I can now log in with the new credentials. |
|<u>Manage Profile</u><br>As a learner,<br>I want to update my name, username, email and password<br>So that my account information remains valid and up to date | - All fields are editable<br>- Input is validated before saving<br>- Confirmation message is shown before updating | My changes are saved and I can see the updated details. |
|<u>Learning Progress</u><br>As a learner,<br>I want to view my achievements, day streak and total XP<br>So that I can track my progress and stay motivated | - Achievements, day streak and total XP are displayed<br>- Data is updated after a task is completed | I am able to view my learning progress. |
|<u>Camera Input for Translation</u><br>As a user,<br>I want to input signs using my device's camera<br>So that it can be translated into spoken and written language in real time | - Camera access is granted and working<br>- Signs are detected and captured | I have successfully entered a sign via the camera for translation. |
|<u>Upload Input</u><br>As a user,<br>I want to upload images and videos from my device<br>So that they can be translated into spoken and written language in real time | - User has uploaded a supported file format | The media I have chosen has been successfully uploaded and is now being processed. 
|<u>Translate Letters</u><br>As a user,<br>I want to sign individual letters<br>So that they can be translated into spoken and written language in real time | - System recognises the individual signed letters from the input<br>- Signs are translated accurately<br>- Signs are translated in real time<br>- Translated signs are output as text and audio<br>- Letters appear in the correct order if multiple are signed | The letters I have signed are accurately translated and displayed immediately. |
|<u>Translate Phrases</u><br>As a user,<br>I want to sign short and commonly used phrases<br>So that they can be translated into spoken and written language in real time | - System recognises the signs from the input<br>- Signs are translated accurately<br>- Signs are translated in real time<br>- Translated signs are output as text and audio<br>- Output matches the intended meaning | The phrases I have signed are accurately translated and displayed immediately. |
|<u>Translate Sentences</u><br>As a user,<br>I want to sign full sentences<br>So that they can be translated into spoken and written language in real time | - System recognises the signs from the input<br>- Signs are translated accurately<br>- Signs are translated in real time<br>- Translated signs are output as text and audio<br>- Output matches the intended meaning | The sentences I have signed are accurately translated and displayed immediately. |

# Use Case Diagram 

# Functional Requirements

# Architectural Requirements 

## Quality Requirements 

## Architectural Patterns 

## Design Patterns 

## Constraints 

# Technology Requirements
