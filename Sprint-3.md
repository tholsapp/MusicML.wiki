# Scrum Master
 Troy Holsapple

# Goal
* Complete end-to-end for feature extraction and model training and testing
* Enable frontend to allow users to upload audio files in `wav` format
* Setup project setup, i.e. audio file conversion and correct project director structure

# What Was Achieved

The end-to-end has been setup for feature extraction and training and testing the model. Along with this end-to-end there are utility functions I implemented to help out with opening/saving plots, features, and other data that is generated or used by the project. At the moment the end-to-end is working for the machine learning aspect of the project but I am not happy with the results I am getting from the classifier. I believe I need to fine tune how I am extracting the features, I am currently splitting training (70%) and testing (30%) data, but my prediction rate is about 50%. Using a confusion matrix I see what genres are being selected wrong, this helped me to come up with a conclusion that I am not extracting enough unique features for the algorithm to distinguish between a few genres, such as blues, raggea, hiphop, and jazz. I either need to fine tune my feature extraction or reduce the number of genres I am using, some of the genres may overlap with each other due to individual style. I have also enable the frontend to allow file uploads in wav format. More work is needed for the frontend to have a more friendly interaction with the classifier I created. The next iteration will focus on the end-to-end of the backend and frontend. Once that is completed I will focus on fine tuning the classifier to have a higher correctness of its prediction rate.  

# Supporting Documents

Git Repository - https://github.com/tholsapp/MusicML

Closed Issues - https://github.com/tholsapp/MusicML/issues?q=is%3Aissue+is%3Aclosed

Sprint Board - https://github.com/tholsapp/MusicML/projects/1

