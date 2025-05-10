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

The Firebase CLI will be needed in order to log into a Firebase account in the command line and deploy the code to its linked Firebase project.

You can find the link to download this CLI [here](https://firebase.google.com/docs/cli).
![image](https://github.com/user-attachments/assets/cc7e6096-7738-468d-93cb-eb9b47958aea)

Once this installation has been completed, you should type `firebase` to verify that it's working.

