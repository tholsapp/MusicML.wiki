# Scrum Master
 Troy Holsapple

# Goal
* Split up file structure to include _music_ml_frontend_ and _music_ml_backend_
* Implemented a basic Flask template to prove that I can have a web based application
* Implemented classes to represent Audio files to abstract away file handling


# What Was Achieved
Set up a basic flask application to prove that a web based display of the project will be a viable option. While setting up the flask application I split the file structure to include a _music_ml_frontend_ and _music_ml_backend_ directory. Using this approach we can also avoid name collisions in case the frontend and backend share common file or class names. Removed dummy testing with Tests for custom exceptions. Implemented _Audio_ class to abstract away file handling. This way we only deal with our custom class, and we can ensure a Audio class is initialized if and only if the source file path given is a valid path, otherwise the class is not initialized.

# Supporting Documents

Git Repository - https://github.com/tholsapp/MusicML

Closed Issues - https://github.com/tholsapp/MusicML/issues?q=is%3Aissue+is%3Aclosed

Sprint Board - https://github.com/tholsapp/MusicML/projects/1

