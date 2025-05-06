A number of Google Firebase services are vital to the function of the Film Archive as a web service. Note that all of these services can be managed in a browser using the Buzz Studios Google account.

# Firebase services

## Google Cloud Storage
This service allows enterprises to create storage buckets that contain any assets or files necessary for their products. These can include static assets as well as user-uploaded media. These files can be managed using the Cloud Storage console, [accessed here](https://cloud.google.com/storage?hl=en). Users can set general permission rules for access to these files.

The storage bucket we have created using this service is where all films, thumbnails, scripts, and captions live. Once they are uploaded using the admin page, they are stored indefinitely in this bucket. It's worth noting that superseded versions of files are not erased, so you may find several different versions of various films or their related resources in this bucket. All files when uploaded through the website are named by their film ID (decided when first added), plus the Unix timestamp of their upload time.

Our objective is to ensure that only authorized users may access these files. Thus, everything that is uploaded is not directly accessible through the storage bucket—a dedicated security process is required. More on that later.

## Google Firestore
Google Firestore is a non-relational database service. You may or may not be familiar with the concept of relational databases, which are a more old-fashioned method of managing databases. SQL databases are an example of relational databases. Non-relational databases are more loosely-structured—rather than being organized into tables, data is organized into collections that contain documents (which, in turn, contain fields).

All of the metadata associated with films on the Film Archive is stored and accessed via Google Firestore. The Cloud FIrestore console allows for very quick and user-friendly changes to the data if necessary, as well as the access security rules. Security rules are an important note that will be discussed in the next section.

There exist three production collections as of 2025: `films`, `actors`, and `users`.
* `films` contains records of every film on the website. Every film must have a record associated with it in Firestore in order to appear on the film selection page. Films are identified by ID strings decided by the user when uploading (e.g. "abundance," "alaicr," "rulesofimprov"). These IDs are also provided as URL suffixes when routing to the watch page.
* `actors` contains records of individual actors who have appeared in Buzz Studios productions. Since many appear multiple times, creating an individual record for each actor allows them to be associated with all of their relevant films. Services such as IMDb do so on a much larger scale and use more complex data structures to do so. For our purposes, a collection of actor records will suffice. These records are identified by randomly-generated numbers.
* `users` defines which users are allowed to add or mutate data in the Firestore database or the Cloud Storage bucket via the services offered on the website. Since the admin page uses a passwordless login, 

# Security rules