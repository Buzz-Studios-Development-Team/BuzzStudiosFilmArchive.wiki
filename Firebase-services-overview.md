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
* `users` defines which users are allowed to add or mutate data in the Firestore database or the Cloud Storage bucket via the services offered on the website. Since the admin page uses a passwordless login, we only need to store the authorized user's email address here, as well as the role they've been afforded. The currently-existing options are `admin`, `exec`, and `curator`.

Each collection also has an associated sandbox version (i.e. `films-sandbox`). These allow local testing to proceed in a manner that is separate from the production buckets.

## Cloud Run Functions
A key service provided by cloud computing providers is the ability to create microservices that can be called upon through web requests. These services take the form of functions, which can be written in any language preferred by the user. These functions are written in a web interface provided by the cloud computing provider and deployed as a web endpoint. Parameters are passed in via GET or POST parameters and their responses take the form of standard HTTP requests.

For the purposes of the film archive, two of these functions have been rolled out. See the dedicated page for more information.

## Cloud CDN
Under the umbrella of Network Services, Google Cloud also offers the opportunity to launch a content delivery network, or CDN, for your projects. CDNs are massively helpful as an intermediary between the website and the storage buckets. Costs scale linearly with individual accesses of the storage buckets, and CDNs flatten this curve significantly by caching content. For example, if one were to watch Nightmare Due North, the film file would persist on the CDN itself for a limited amount of time, and reloading the page or accessing the film again would not incur any additional cost.

Settings for the Cloud CDN can be managed under the Network Services tab, and its IP address can be found under "Load balancing." This IP address has been configured in DNS to be associated with the subdomain `cdn.buzzstudios.org`. Visiting this URL is not particularly useful, as you will not have the proper permissions on your own to access any content. The authentication process will be described in more detail on a separate page. Any time that the website loads a film file, a thumbnail, a script, etc, it is accessed through the CDN and not from the storage bucket itself.

# Security rules
Security rules are a vital and unique element of the Google Firebase ecosystem. Unlike many other cloud services, Firebase's API keys are not considered to be confidential. They are stored in a `.env` file that is shared locally among contributors and passed into database access requests directly in JavaScript. This is considered safe because access control for Firebase services is instead presented in the form of security rules, which can be configured in graphical user interfaces on the Firebase service websites.

This is most relevant for the Firestore database, which should only be written to by authorized users. Below is an example set of security rules for the `films` collection.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /films/{film} {
      allow read: if true;
      allow update: if request.auth != null && request.auth.token.email_verified && exists(/databases/$(database)/documents/users/$(request.auth.token.email)); 
      allow create: if request.auth != null && request.auth.token.email_verified && exists(/databases/$(database)/documents/users/$(request.auth.token.email));
      allow delete: if false;
  }
}
``` 
This may look a little overwhelming at first, but here's the rundown:
1. Film metadata is considered public information. Thus, anybody can read it, authenticated or not.
2. Only users authorized via the `users` collection should have the ability to change existing data in the `films` collection. Database requests in JavaScript allow an object containing information about whether the active user has been authenticated to be passed in. Thus, we can check to see if a valid authentication has taken place for this request. We first check to see if any authentication has taken place at all, as well as whether this authentication resulted from an email link verification. However, do note that anybody can authenticate themselves using a passwordless login request, but only those listed in the `users` collection are considered to be genuine users. We then ensure that this user's email is contained as a record in the `users` collection. This line must evaluate `true` for the request to be fulfilled.
3. The same rule applies to creating new data. Only authenticated users who have been granted the proper permissions can add new films.
4. As a temporary safeguard, all deletions are rejected. A film can be removed from display by changing its semester to `Do Not Show`.

Here's another example:
```
match /users/{user} {
    allow read: if request.auth != null && request.auth.token.email_verified;
    allow create: if isRole(request.auth.token.email, "admin");
    allow create: if isRole(request.auth.token.email, "exec") && request.resource.data.role == "curator";
    allow delete: if isRole(request.auth.token.email, "admin") && resource.data.email != request.auth.token.email;
    allow delete: if isRole(request.auth.token.email, "exec") && resource.data.email != request.auth.token.email && resource.data.role == "curator";
}

function isRole(uid, role) {
    return exists(/databases/$(database)/documents/users/$(uid)) && get(/databases/$(database)/documents/users/$(uid)).data.role == role;
}
```
Helper functions can be defined in security rules for simplification purposes. This block defines who may modify the `users` collection.

1. User information is only relevant to those using the admin page. Thus, it should only be readable by those with a proper authentication and a verified email. (Suggestion: Tighten this so only genuine users can read this information. Otherwise, this could present a security vulnerability.)
2. Anybody with the admin role can create a user.
3. Those with the exec role can only create curators.
4. Admins can delete any user except themselves.
5. Execs can delete any curators, but not other execs or themselves.

These rules are only as good as their robustness against creative attacks, so make sure to cover all bases!

# Existing cloud functions
Two cloud functions have been deployed for the purposes of the film archive.

## request-film
`request-film` is very heavily used by the film archive, and it is a fundamental step in the process of authenticating and retrieving a film. This function expects three arguments to be passed in, either in the URL arguments or in the body of a POST request:

* `title`: The title of a film whose associated file is being requested. This can include the video file, thumbnail, script, or captions.
* `film`: The name of the file we're requesting, such as `geiger.mp4`.
* `code`: The hash of the access code that the user typed in, if applicable.

The Cloud Run function has the ability to access our Firestore collection. It does so and checks to see if the film we're requesting has an access code. It will then use the bcrypt library to see if the provided hash matches the hash of the true access code that Firestore has stored. If the film is access-restricted and the passwords don't match, we reject the request.

Otherwise, we continue on and set an expiration time by adding 60 minutes to the current date and time. We then subtract the date and time of the start of the Unix epoch (January 1, 1970 at 12:00:00 AM) and turn the result into a Unix timestamp. Our Cloud CDN has been configured to use a secret signing key that we've named `july2023`. The signing key is stored as an environment variable in this cloud function, and our Cloud CDN also has access to it.

The function then forms a complete URL for the CDN, which includes the expiration timestamp and the key name as GET parameters.
`https://cdn.buzzstudios.org/geiger.mp4?Expires=1234567890&KeyName=july2023`

Finally, we create a message authentication code by hashing the URL using the signing key. This produces a short digital signature that represents the authentic and unmodified form of our request URL. This signature is then appended to the URL itself as an additional parameter.
`https://cdn.buzzstudios.org/geiger.mp4?Expires=1234567890&KeyName=july2023&Signature=84c29un2983nycrnr1`

The cloud function will return this signed URL to the film archive, which will then load this URL into an HTML video player in order to serve the video content. When this request is made to the CDN, it will first remove the signature parameter from the URL, and then it will take the `july2023` and produce a hash of the rest of the URL. If the message has been untampered with, the same signature should result, and access can then be granted. This process is provided as a service by Google Cloud.

### What's hashing?
Hashing is a process that allows data to be turned into a constant-length, consistently-appearing digest that serves as a signature for the data. The key points of a hash are that:

* Messages of any length are converted into a string of data that is always the same length. For example, certain hashing algorithms will always generate a hash value that is 128 bits long, no matter how long or short the input is.
* Since there are many, many more possible messages than possible hashes, we expect there to be collisions (messages that convert to the same hash). However, it should be computationally infeasible to find two messages that result in the same hash, or to reverse the hash function.
* Since hashes theoretically cannot be reversed, we should not store plaintext passwords in databases. Instead, we should store their hashes, so that we can simply hash a user input and see if that matches the stored hash.

**Example:** I set my password to be "kidnamedfinger." The hash of "kidnamedfinger" is 892huoisldkjf3l2k. The website stores 892huoisldkjf3l2k as my password in its database. When I type "kidnamedfinger" again, it should always result in 892huoisldkjf3l2k again, which allows the website to verify me. It would take an unmanageable amount of computing power to figure out that 892huoisldkjf3l2k becomes "kidnamedfinger," especially because a great many plaintext inputs that are unrelated to each other will always result in 892huoisldkjf3l2k.

Some hash functions will use a key as an input, which allows the output to be varied in a manner predictable by the proper parties. This enables us to use HMACs, or hash-based message authentication codes. These codes are used to sign messages that are being exchanged between trusted parties, such as between our Cloud Run function and our Cloud CDN. This is a symmetric key, meaning that both parties have been pre-configured to use the same key for encryption and verification.

The idea behind a message authentication code is that we want to add a little bit of data to a message that can prove two things: the message was sent by who it claims to be sent by, and it was not modified (say, by a man in the middle) on the way to the recipient. The reason this works with HMACs is because:

* Only our trusted parties should have the symmetric key. Thus, nobody else would be able to produce the same hashes, because they do not have the key. This is most relevant for access-restricted films, as our cloud function makes the decision to grant access or not based on the verification of the password. This is authentication.
* If the message itself (in this case, the URL contents) are changed in transit, the message will not hash to the same value upon arrival. For example, let's say that I generated a link to Geiger using our cloud function, and I then changed the URL to request John's Blender instead. The URL would no longer work. This is integrity.