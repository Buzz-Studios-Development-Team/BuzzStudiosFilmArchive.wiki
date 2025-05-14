This page will discuss the cloud infrastructure that supports audit logging, why it's important, and how to maintain it.

# What is audit logging?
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

# Google Cloud services

## Google Pub/Sub
As discussed in the Firebase overview, Pub/Sub allows for the creation of topics to which applications can publish messages, as well as subscriptions that will receive these messages and communicate them with other services. If you visit the Google Cloud Pub/Sub window, you'll see three important tabs—Topics, Subscriptions, and Schemas. All three are interlinked with one another—we look to publish data to a topic we've configured using a schema we've defined for the incoming data, and the subscription is configured to send that data to BigQuery.

The audit logging schema is as follows:
```
timestamp (int) — Unix time of the action
ip_address (string) — Currently unused
user_email (string) — The email associated with the user involved
user_name (string) — The name of the user involved
user_action (string) — A description of what took place
result (string) — Indicates success or describes failure
```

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
We've configured a cloud run function that receives audit logging information through HTTP requests. The URL to this cloud function is provided in the form of an environment variable. From there, two functions have been provided that can be used anywhere in the project assuming the proper imports:

```
formLogObject(user_email, user_name, user_action, result) — Returns a dictionary object with the proper key names, timestamp and IP filled in automatically
publishLog(log) — Forms a POST request to the audit logging function and sends the provided log
```

CORS policy for the cloud function requires these requests to come specifically from films.buzzstudios.org. The cloud function contacts Google Pub/Sub and publishes the message.

# Ensuring proper logging
All database actions within the film archive should be accompanied by proper logging. This allows for our records to be as robust as possible and for deficiencies to be easily recognized. Actions warranting logging include:

* Retrieving the contents of a collection
* Uploading a file to Google Cloud Storage
* Requesting an AI translation of captions
* Updating the contents of a film record in Firestore
* Adding, deleting, or modifying actors
* Changing the order of films

Any new features in the same vein should have logging added. Here's an example of a simple update call to Firestore being accompanied by logging:
```
updateDoc(ref, { order: i })
.then(() => {
    publishLog(formLogObject(props.Email, 
    props.Name, 
    `Updated order of film ${sortedFilms[i].id} to ${i}`, 
    `Success`));
})
.catch((error) => {
    publishLog(formLogObject(props.Email, 
    props.Name, 
    `Could not update order of film ${sortedFilms[i].id} to ${i}`, 
    `Failure: ${error.message}`));
});
```

This ensures that successful or unsuccessful results are both logged.

Asynchronous accesses should look like this:
```
try {
    var db = getFirestore();
    var coll = process.env.REACT_APP_USE_SANDBOX === "true" ? process.env.REACT_APP_FILMS_SANDBOX : process.env.REACT_APP_FILMS_COLLECTION;
    var getStatus = query(collection(db, coll));
    var status = await getDocs(getStatus);

    publishLog(formLogObject(props.Email, 
         props.Name, 
         `Successfully retrieved ${coll} collection`, 
         `Success`));
}
catch (error) {
    publishLog(formLogObject(props.Email, 
    props.Name, 
    `Failed to retrieve ${coll} collection`, 
    `Failure: ${error}`));
}
```

Well-written logs should include the following information:
* What collection had modifications attempted
* What the attempted modifications were
* Any accompanying error messages
* What the purposes of these requests were (such as the film order tool generating a list of semesters)