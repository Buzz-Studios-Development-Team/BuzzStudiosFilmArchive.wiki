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

Authentication is carried out using signed URLs. If you're not familiar with public key cryptography, here's a quick rundown.

### Public key cryptography
Public key cryptography is a vital part of Internet communication and general security, and it is a quite interesting subject on its own. I won't go too much into the math, but public key/asymmetric cryptography takes advantage of the infeasibility of modern computing systems to solve certain problems in an amount of time that humans will still be on this planet for. Say we took two extremely large prime numbers and multiplied them together—we could then, from this value, derive two numbers that can be used as exponents for our encoded or decoded messages. The result is two keys—one the encryption key, and one the decryption key.

Asymmetric keys can be used for a few purposes, but the main headline is that one of them will be designated the public key and the other the private key. In the context of secure communication, here's how they can be used:

1. Alice wants to send a message to Bob, so she takes Bob's public key, which is available to anyone, and uses it to encrypt her message.
2. Bob receives Alice's message and decrypts it using his private key. Since he is the only person who should ever have access to the private key, in theory, only he should be able to decrypt and read the message successfully.

In our context, they can be used in reverse to create digital signatures. Digital signatures are used to accomplish two things: authentication (the message came from who it claims to be from) and integrity (the message was not altered en route to the recipient).

1. Alice wants to send a message to Bob. In the simplest implementation of this, she encrypts the message using her private key and attaches it to the message. Note that in this example, the message is being sent in the clear with the encrypted form attached to it as a signature.
2. When Bob receives the message, he can take the encrypted form of the message and decrypt it using Alice's public key. If the result matches the original message, he knows that only Alice could have possibly created the original signature, and that the original message was not spoofed or changed.

The latter example is what the Cloud CDN authentication process uses to control access to the films in the storage bucket.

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