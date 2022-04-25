### Adrien
Last week I worked on two main tasks. In the first one I fixed an urgent bug in the sign in activity with the help of Alexis. The second one was to design multiple logo for the app and let the team chose which one they prefer. 

What I still need to do in this sprint is first (after the vote) change the design to of the app to fit the new choosen logo. Another task I need to do is implement UI for the settings activity.

### Alexandre
During these two last weeks, I implemented the backend of the messaging app. My task consisted in finding a communication protocol to create conversations between the person in need of help and any user willing to help. I then implemented this protocol by creating the objects related to the messaging and adding communication to the database to create conversations. The main challenges resided in the fact that most of the communication is concurrent and I thus had to do quite a few additions to our database to allow for such concurrent accesses.

Since I have scheduled my time to finish my task last week, I'm now done for this sprint.

### Alexis

During these last two weeks, I worked on implementing an end-to-end communication alert system that is set up in case of an emergency. This complex task has already been started (and split) during the last sprints by other teammates, but the most important bit of putting everything together was still present. I thus adapted the existing bits of code of both parts of the communication to make them compatible with each other. Since there were a lot of bugs in the existing code base, it took a bit long than expected (circa 9h). Nevertheless, I made the basic case (as well as some edge cases) work efficiently with little changes to my teammates code. 

I still have to clean up my code, add documentation and tests to achieve my final goals as set in the sprint planning. This will probably take me circa 5h, which means that I am still on track for 14h this sprint. 

### Emilien
During the first week of this sprint, I worked on fixing the tests for the activity AwaitHelp so that they pass on Cirrus and implemented a feature that allows the users to indicate an emergency contact that they can call easily while asking for help. The contact is also communicated to the person coming to help. A challenge that consumed quite a lot of time was that I first went on the idea that the user would be able to select its emergency contact from its own contacts registered on its phone. After a significant time investment I resolved to a simpler version asking the user to manually enter its emergency contact, but the basis for using the phone's contacts exists and will probably be a feature for a next sprint.

### Hind
During this sprint, my main task was to create a new portal for medical professionals. I implemented the authentication mechanism which requests a proof file of the professional status of the user, once it's uploaded it is stored in Firebase cloud storage for validation and the user is not asked to be authenticated again. I also designed the main page of the new portal with the relevant parts.

With this I have finished all my tasks for this sprint.

### Wiam
My tasks during this sprint were about the front end of the messaging feature we decided to include in our app. To this end, I designed the   Chat Activity and the Latest Messages UI. As well as, the new conversation, sent and received text messages design. I also worked on the mechanism that displays the correct message on the correct layout based on the messenger's value. 

I had decided to work on this during the spring break week, so I am now done with this task and have already merged my branch. 