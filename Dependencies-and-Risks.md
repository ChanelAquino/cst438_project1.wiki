# Risk 1: Multiple API Requests
An issue that may arise when utilizing the app is maintaining cross communication between multiple users. We may need to use an API that can handle multiple user connections to a server. When gathering resources for our app, we need to make requests to several third party APIs. We need to make sure that each requests produces a response that has successfully obtained data. 

# Risk 2: Exclusivity and the Autism Spectrum
We also realize that the Autism Spectrum is extensive and that our app addresses only a sliver of this. While we hope to develop a mobile app that is as inclusive as it can be, we will keep our focus very concentrated for the purposes of this project.

# Risk 3: Designing a Secure Database
Since all users will be required to create an account to use the application, we will have to make the database secure when fetching user login information. Also, when a parent or caregiver initially creates an account, they have the option to send an invitation to an individual with Autism. The invitation is a key which allows the individual to create an account that is linked to the person who sent them the key. We will need to make sure all keys are randomly generated and stored securely so that not anyone can use the key to create an account.

# Risk 4: UI and Functionality
The UI must react appropriately as it was programmed. If a user clicks on the task tab, they should be able to see what is supposed to be listed in the task tab. Therefore, it is important that background processes can render the UI correctly.

# Dependencies
## APIs
* [Todoist](https://developer.todoist.com/sync/v7/#get-all-projects) or [Wunderlist](https://developer.todoist.com/sync/v7/#get-all-projects)
* [Traitify Personality API](https://app.traitify.com/developer)
* [Google Cloud Natural Language API](https://app.traitify.com/developer)
* [Imgur](https://apidocs.imgur.com/)
* [Voicerss](http://www.voicerss.org/)
* [Pixabay](https://pixabay.com/api/docs/)
* [OkHttp3](http://square.github.io/okhttp/3.x/okhttp/okhttp3/package-summary.html)
* [JAXB](https://docs.oracle.com/javase/8/docs/api/javax/xml/bind/package-summary.html)
* [SkyBiometry Face detection and recognition](https://skybiometry.com/documentation/)

## Toolset
* CircleCI
* GitHub
* Android Studio
* JUnit
