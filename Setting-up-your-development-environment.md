There are a few things you'll need to do in order to get started with contributing to the software needs of the archive.

## Requirements

### Git
The first thing you should do if you haven't already is download Git. If you're new to Git, I highly recommend installing the CLI and using it in the command line. It's a non-negotiable skill for any collaborative project or industry job.

Git is a version control system that allows users to track changes to a codebase, work separately on different branches, merge work in an organized fashion, and keep a history of all changes made to the code. If you're unfamiliar with Git, I highly recommend you read a tutorial on basic Git commands and why they're necessary.

As you can see on this repository, the master branch is where the approved, deployed form of the website lives. Viewing any other branches will show you alternative histories of the code where contributors have worked on new features, fixes, or other changes that have not been integrated into the master branch yet. This takes place in the form of pull requests, which are accompanied by code reviews. When you're assigned an issue, your job will be to create a new branch for the resolution of that issue, commit work to it, and open a pull request when you believe it's ready for integration into the website.

To check to see if Git is properly installed in your computer, open up a command line window and just enter `git`.

### Node.js and npm
Node.js is a JavaScript environment that allows you to carry out local testing on your computer. It also includes the Node Package Manager, or npm, which is used to install dependencies for our web project. These dependencies are stored as files in the codebase, so you'll only need to use this when new dependencies are needed. Examples of Node.js packages this project needs to run include `react` itself, `react-router-dom`, `bcrypt` for password hashing, `firebase`, and `mui`.

To see if Node.js and npm are installed, open a command line window and enter `npm`.

### Firebase

In order to synchronize the website code with our Firebase project, you'll need to install the Firebase CLI. This CLI allows Firebase projects to be linked with codebases and configured accordingly. The main thing you'll be using these commands for is to publish the latest version of the master branch to the project that exists in the club's Firebase account.

When you have Firebase installed, you should run the command `firebase login`. This should be done by the archive supervisor using the Buzz Studios Google account. The supervisor will then have the ability to make these synchronizations when necessary.

To check if Firebase is installed properly, open a command line window and enter `firebase`.

## Configuring your environment variables
In order to run properly, our project requires a file called `.env`. This file contains environment variables, which include configuration information as well as sensitive keys we'd like to obfuscate from the public codebase. Thus, you won't find this file in the repository—it will need to be manually shared with you by the archive supervisor.

All environment variables in a React project need to be prefixed with `REACT_APP`. You'll notice that the first section of the `.env` file includes a boolean value as to whether the sandbox buckets should be used, as well as the names of the production and sandbox buckets for each collection. Other variables include the addresses of the project's storage buckets, as well as the identifying API keys needed to connect to Firebase. This file should not be made available online for any reason.

The most important flag you'll see in this file is the variable `REACT_APP_USE_SANDBOX`. Changing this value to `true` will change the Firestore collections used by the project to hidden alternatives, allowing us to safely test new changes without adding new films to the public-facing form of the website. It's very easy to accidentally leave this on when deploying the website, so always double check that this is set to `false` before making a deployment to Firebase.

## Launching the development server
Of course, the first thing you'll need to do is clone the repository. You can do this by navigating in the command line to the directory of your choice and running `git clone https://github.com/Buzz-Studios-Development-Team/BuzzStudiosFilmArchive.git`. It won't take long for the files to be downloaded. Now, you can go ahead and create a new branch for whatever issue you're working on by cd'ing into the repository and running `git checkout -b descriptive-branch-name`.

Place the `.env` file in the root directory of the project. It should live alongside files such as `firebase.json` and `README.md`.

Now that you have all your command line tools and your environment variables have been added to the codebase, you can go ahead and launch a local version of the website to view all your changes in real time. Go ahead and set the sandbox flag to true, and then navigate to the root directory and run `npm start`. After a few seconds, a new browser tab should be launched with the destination `localhost:3000`. You should now see the website, albeit with different films assuming you've toggled the sandbox collections.

Feel free to make changes to the code while this is running. Every time you save a file, it will reload the current page to display your changes in real time. Depending on what you're working on, this may be more helpful at certain times than others. For example, any stylistic changes will be immediately obvious, but database-related changes will require some manual testing.

Keep in mind that changes to environment variables will only take effect when the server is launched, so if you need to change any of them for any reason, you'll need to stop the server by running `Ctrl+C` in the command line, saving the changes, and starting the server again.