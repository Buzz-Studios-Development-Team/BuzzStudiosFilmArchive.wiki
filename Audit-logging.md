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
As discussed in the Firebase overview, Pub/Sub allows for the creation of topics to which applications can publish messages, as well as subscriptions that will receive these messages and communicate them with other services. If you visit the Google Cloud Pub/Sub window, you'll see three important tabs—Topics, Subscriptions, and Schemas. All three are interlinked with one another—we look to publish data to a topic we've configured using a schema we've defined for the incoming data, and the subscription is configured to send that data to BigQuery.

## BigQuery
If you search up BigQuery in the Google Cloud console, you'll see a database called audit-logs with a single table called logs. This table follows the same schema as the schema named logger, which is what the audit logging topic and subscription are associated with. This allows all of the topic, subscription, and destination database to agree on the format of the data.

If you're not familiar with SQL, it may be beneficial to look up online introductory courses/modules on how to query databases with it. However, for these purposes, the following command should serve you well assuming you only intend to look at the audit log. Click on the button that says "Query" and replace the contents of the text window with the following command.

```
SELECT * FROM `buzz-studios-7f814.audit_logs.logs` ORDER BY timestamp DESC
```

To break this down:
* SELECT simply lists the contents of the rows in the table that match your parameters.
* The * operator indicates we'd like to view every column in the table.
* FROM, followed by the database and table identifier, indicates where the data should come form.
* ORDER BY timestamp DESC sorts the rows by Unix timestamp, most recent first.

We have also connected this database to a Google Sheets file that can be accessed through the private archive resources. Keep in mind that it does not refresh in real time—you'll need to click the refresh button in the lower left corner of the sheet after you open it to see the latest audit logs.

## Cloud Function
