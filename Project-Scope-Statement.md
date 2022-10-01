## Table of Contents
- [Project Name](#project-name)
- [Project Deliverables](#project-deliverables)
- [Project Exclusions](#project-exclusions)

## Project Name

### Achilles

## Project Deliverables

### October 1, 2022 - Deliverable 1

* Gathering data and understanding the Podiatry industry.
  - We phoned Guerin-Stewart Podiatry Clinic on September 18, 2022, to book a short interview with a podiatrist. The earliest they will call us back will be mid-October. 
  - We emailed Tim Maciag, our professor, in the hopes of him reaching out to podiatrists within the University of Regina. 
* Finalizing development stack
  - After extensive research on modern app development stacks, we eventually boiled down to React Native for our front-end development, NodeJs for our back-end development, and Postgres as our database. 
* Add project documentation
  - We need to begin writing various documentation (such as this one) for the start of our project. The early documentation will be sparse, but it is nice to lay down the groundwork for the documentation needed in the future. 
* Develop Lo-Fi and Hi-Fi designs
  - Thanks to [@AhrasAli](https://github.com/AhrasAli), we now have the Lo-Fi design of our application and our Hi-Fi design. The Lo-Fi is created in pen and paper, while the raw animated Hi-Fi is designed through Adobe Xd.
  - While our final product may look different from these designs, it is a tremendous help to have a basic layout to reference and not waste time deciding the moment. Thanks, Ahras!

### November 1, 2022 - Deliverable 2

* Implement a questionnaire for users to fill out
  - For our first MVP, we need a basic fillable questionnaire for the users to complete. This questionnaire must be simple for the users to describe and portray their feet concerns as concisely as possible.
  - The answers for the questions will be in the form of multiple choices instead of a textbox to reduce user errors such as spelling mistakes and overall reduce the randomness of answers. 
* Deliver a User-friendly UI
  - We need to develop a colour palette that is easy on the eyes and high contrasting buttons for users to spot quickly. We also need to introduce some icons as they are faster and easier to analyze than words. Our UI's overarching goal is to be simple, non-cluttered, consistent, purposeful and precise. We might also introduce default options for common answers and use cases to reduce user burden. 
* Develop a rudimentary app for Android 
  - Ahras and I have access to Windows computers. Therefore, it would make the most sense to first develop this application on Android as it will be easier. 

### December 1, 2022 - Deliverable 3

* Implement results based on the questionnaire answers. Either manually (yikes) or with a search engine API. 
  - After users fill in the short questionnaire, we will need to take those answers and analyze them to determine the possible root cause of their problems. 
  - We can manually enter every result for all the combinations of answers we get. This method is painful and not scalable in the long run because adding just one more question would result in refactoring multiple results, if not all. 
  - Ideally, we implement a search engine or use google search API to scrape the results. 
  - More research is needed for this step
* Develop the app for iPhone
  - At this point, we should also look into developing the app for iOS. Ahras has a MacBook and could start looking into it on his end. But, I would also like to acquire a MacBook so we can develop this app for iOS.

### December 31, 2022 - Deliverable 4

* Finish the first MVP that takes the answers from the questionnaire and displays results and possibly mediation methods.
  - This will be the first MVP or release 1.0.0. of our application. It should have a complete and user-friendly UI, questionnaire, and results page. 
* Introduce the photo and AI components of the app
  - After finishing our first MVP, we need to start implementing the AI component of our project. The general idea is to implement object detection AI using Python and TensorFlow. The object detection AI must detect physical abnormalities on the feet, such as corn and calluses. For this, we need access to an extensive image database. We either take a bunch of photos ourselves from our volunteers or use Google's OpenImage image database. 

## Project Exclusions

- As of now, we will not be introducing hardware components such as sensors, physical cameras, or 3D printed housing for phones. 
- We will also limit the number of medical conditions for our AI to detect. I might be able to expand the list if time and resources allow.
- We will not be introducing voice demands as of now. 