This page will look to get new archive developers up to speed on how to clone, locally run, and publish the project.

# Base Requirements

## Git
If you're a first or second-year student and have not had collaborative programming experience in the past, Git may be new to you. If this is the case, please read below. Otherwise, you likely have the Git CLI installed on your computer already, so you can skip ahead to the next section.

Git is what's known as a version control system. When several people in an organization are collaborating on the same software project, how do we keep a detailed history of the changes and updates that have been made? How do we back up this history so that we can revert to old versions as necessary? How do we cleanly separate work in progress from what our "customers" see online? All of this is provided by Git.

The fundamental unit of Git is the repository. A repository is simply a directory of files that we would like to track the history of. If you take a look at the "Code" tab of this repository on GitHub, you'll see all of the files that make up the archive. What you'll be viewing there is the master branch—that is, all of the code in that version of the project has been vetted, approved, and is likely active on films.buzzstudios.org right now. If you click around, you'll be able to view other branches, which contain additional work for new features or fixes that have not yet been completed.

I would recommend you go ahead and read this guide to the basic Git workflow and watch YouTube videos on the topic if needed. Having a solid understanding of what Git is and what purpose it serves will help you immensely when working on this project. Besides, you'll need it for any internship or job that's coming up.

[https://rogerdudler.github.io/git-guide/](https://rogerdudler.github.io/git-guide/)

### Installation requirements

You should go ahead and visit [git-scm.com](https://git-scm.com/). From there, click on Downloads.
![image](https://github.com/user-attachments/assets/1d2b0397-1276-4ff7-b7b0-7184e694b81b)

From there, go ahead and download the installer for your operating system. You can use all the default installation settings. Make sure `Git from the command line and also from 3rd-party software` is selected.

Once this is done, open up a command line window and just type `git`. You should see a list of different subcommands. This indicates you've installed it successfully.

## Firebase
Google Firebase operates in a similar manner to GitHub, where a remote form of the project exists on the Firebase servers and we simply synchronize the latest approved versions of the code with what's hosted in our Firebase account. This Firebase project is owned by the Buzz Studios Google account under the ID `buzz-studios-7f814`. Opening it up in the Firebase console will present a screen like this:

![image](https://github.com/user-attachments/assets/7598f05d-7a7c-4b3e-ab59-b3cbfcf1bbb0)

You can also see the full deployment history of the website. This log shows every time new code was synchronized with the project in our account, allowing the live version of the website to be updated.

![image](https://github.com/user-attachments/assets/562a62bd-d2cf-44af-a830-ce571b0534f1)

The exact policy is up to the archive supervisor, but it should be assumed that access to this Firebase project begins and ends with the Exec Team and the designated supervisor. Depending on the development specialties of different individuals on the team, the supervisor can grant access to their Google accounts on a contributor basis. Ideally, however, I would suggest that the archive supervisor be the only person deploying new releases of the code to the website. Thus, the following is only relevant to the archive supervisor.

### Installation requirements
The Firebase CLI will be needed in order to log into a Firebase account in the command line and deploy the code to its linked Firebase project.

You can find the link to download this CLI [here](https://firebase.google.com/docs/cli).
![image](https://github.com/user-attachments/assets/cc7e6096-7738-468d-93cb-eb9b47958aea)

Once this installation has been completed, you should type `firebase` to verify that it's working.

## Node.js
The last thing you'll need to install is Node.js and npm. Node.js is the JavaScript environment that is needed for React to run, and npm is the package manager that allows all the necessary dependencies to be installed.

While the repository includes a .json file detailing all of the dependencies expected for the project to have, these dependencies are not checked into the codebase. You'll just need to install them once you've set up the project—more on that later.

### Installation requirements
The first thing you'll need to do, of course, is install Node.js. [Here's the link.](https://nodejs.org/en/download)
![image](https://github.com/user-attachments/assets/e12c3272-9e2a-47c0-8971-aec010da8389)

Once this has installed, open up a command line window and run `npm` to double-check.

# Initial project setup
Now that you've installed your dependencies, you'll want to open up a command line window. Use the `cd` command to change to a directory, such as Documents, where you'd like the code to live on your computer. I'd read up on simple command line instructions such as `cd` and `dir` if this is new to you.

Once you're in the directory of your choice, enter the following:
```
git clone https://github.com/Buzz-Studios-Development-Team/BuzzStudiosFilmArchive.git
```

This command copies the latest version of the master branch to a new folder in your current directory called BuzzStudiosFilmArchive. If it works correctly, you should see this:
![image](https://github.com/user-attachments/assets/0ba276a1-672c-44dc-8163-e52039ac204d)

Now, you'll have a folder called BuzzStudiosFilmArchive with all the code in it that is already linked to our remote repository on GitHub. Open the folder in the IDE of your choice—I myself like to use Visual Studio Code.

If you are the archive supervisor or you've been approved to make deployments to Firebase, you should use the `firebase login` command to authenticate yourself in the CLI.

Once you've done this, run the following:
```
npm install
```

This will install all of the packages named in the `package.json` file and get your environment up to date with what's needed for the archive to run locally. This includes React itself, as well as a number of smaller packages (example include bcrypt, used for hashing, and React Router).

## Environment variables
There's one important step you'll need to take before you can run a local development server, and that is adding an environment variable file. Environment variables are values, often of a configuring and/or secret nature, that we want to centralize in one location that we obfuscate from the repository. If you take a look at the `.gitignore` file, you'll see that `.env` is specified. This means that any file with a `.env` extension won't be tracked by Git, and it won't be uploaded anywhere.

The reason for this is because we want to ensure that public code, such as this repository, does not contain any identifying secrets. While this is not the case with Firebase, for most cloud APIs, API keys are considered sensitive secrets, and leaks can be devastating. Thus, you can think of a `.env` file as containing everything that's considered confidential in this project. If somebody from outside Buzz Studios cloned this code, they'd have to create their own `.env` file with keys from their own Firebase account, rather than ours.

You'll need to ask the archive supervisor to send you the `.env` file separately. When you receive it, you should place it in the root directory of the project. The file structure should look like this as a result.
![image](https://github.com/user-attachments/assets/8e6fcfc8-576a-40ea-9560-1ddfeaaf936e)

One important value that's kept in the `.env` file is called `REACT_APP_USE_SANDBOX`. Setting this value to `true` will cause your local development server to read and write films and actors to and from an alternative bucket, whose names are also provided in the `.env` file. This allows you to test new changes to the film upload system without risking damage to the official film records or putting test film listings into the production website. Generally, you should leave this value set to `true` whenever you're working on the archive locally. The only time you'll need to turn it off will be when it's time to deploy a new version to Firebase.

# Running a local server
You should now be ready to launch a local server to view your changes to the code in real time with. Any time you save new changes to the files, the website will reload to reflect them. This is very helpful for making stylistic changes, but not as much for backend-related changes (since you'll often have to reauthenticate).

Once you're ready to work on the website, open up a command line, navigate to your local repository, and run the following command:
```
npm start
```

![image](https://github.com/user-attachments/assets/9a48f87e-35f6-4fbe-8680-39122b509bcf)

You'll see this, plus any warnings or errors that crop up. Errors will be overlaid on the website itself. A browser tab should be automatically opened for the address:
```
localhost:3000
```

In all likelihood, you won't have any port conflicts with port 3000, but in the event that you do, you'll have to look up how to change it.

You can now navigate to `localhost:3000` to view the website, and any of the same URL suffixes (such as admin or film IDs) will work as normal.

# Deploying to Firebase
If you're the archive supervisor and a new change to the master branch has been tested and approved, you'll need to first make sure you have the latest version of the project in your local repository using the following:

```
git checkout master
git pull origin master
```

After this, the process of deploying to Firebase is straightforward. First, make sure that `REACT_APP_USE_SANDBOX` is set to false. Then, run the following two commands:

```
npm run build
firebase deploy
```

Your changes will then be copied to the project, and the Firebase CLI will indicate that the changes are now live.

