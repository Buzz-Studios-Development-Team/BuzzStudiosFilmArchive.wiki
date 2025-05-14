This page will discuss the cloud infrastructure that supports audit logging, why it's important, and how to maintain it.

## What is audit logging?
Audit logging is the practice of creating a database containing records of every user authentication and modification to website content, organized by timestamp. This allows for a detailed record of which users have made which changes, whether updating metadata or uploading new files. This is important for a few reasons:

* A detailed history of each film listing can be formed.
* Users can be held accountable for their actions if necessary.
* Failures can be documented for debugging and analysis.

Some examples of logs that will appear in the history include:

* Whenever passwordless login links are requested, and to which emails
* Individual accesses of Firestore collections as part of the normal operation of the website
* The attempted upload of a new video/image/etc file and the target filename
* Creation of new records for films, actors, or users
* Modifications made to existing documents and the specific changes that were published

Each log also contains a record of whether the action was successful, and if it failed, what the reported reason was.

## Google Pub/Sub
As discussed in the Firebase overview, Pub/Sub allows for the creation of topics to which applications can publish messages, as well as subscriptions that will receive these messages and communicate them with other services. If you visit the Google Cloud Pub/Sub window, you'll see three important tabs.

### Topics

