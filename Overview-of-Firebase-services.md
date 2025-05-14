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

## Pub/Sub
Pub/Sub stands not for Publix submarine sandwich, but for publish/subscribe. It's a method of communication between services where we have defined specific *topics*, and we can configure our services to *publish* messages to these topics. Separately from this, we create *subscriptions*, where these messages are downloaded from the topic and processed in whatever manner we choose.

The use case we have employed Pub/Sub for is audit logging. Since a small group of different people will be making edits of varying significance to the content of the website, we would like to keep a detailed record of what contributions have been made by which people and when. Furthermore, logging any internal errors that come up will allow us to troubleshoot more easily.

If you visit the Pub/Sub page on the Google Cloud console, you'll see three tabs that are relevant to us: Topics, Subscriptions, and Schemas. We'll talk about this in more detail on a separate page.

## BigQuery
BigQuery is a relational database service provided by Google Cloud that is especially suited toward large-scale data processing. We're not quite using it for that purpose, though the potential remains for large-scale data ingestion if it were ever necessary. Recall that relational databases, as opposed to non-relational databases such as Firestore, have much more rigid schemas and require the use of a querying language such as SQL.

We've created a single BigQuery database with a single table, and this is where all of our audit logs live. More on that on a separate page.

# Security rules
Security rules are a vital and unique element of the Google Firebase ecosystem. Unlike many other cloud services, Firebase's API keys are not considered to be confidential. They are stored in a `.env` file that is shared locally among contributors and passed into database access requests directly in JavaScript. This is considered safe because access control for Firebase services is instead presented in the form of security rules, which can be configured in graphical user interfaces on the Firebase service websites.

Security rules should be designed carefully to minimize data and access vulnerabilities. The existing rules can be found through the Firestore interface in a browser. Examples of the policies that these rules can implement include:

* Allowing public access to film metadata
* Limiting the types of users that each user role can create or revoke
* Ensuring that only verified, allowed users can change film information

The syntax of a set of security rules is as follows.\
`match /collection/{item} { }`\
`allow read: if [condition]`\
`allow update: if [condition]`\
`allow create: if [condition]`\
`allow delete: if [condition]`

By adding boolean statements, access to the database can be controlled. Note that multiple of the same rule type can exist, and they will be ORed together to decide the result. Some factors that are commonplace:

1. Allowing general access to public information
2. Checking if the request contains a Firebase authentication object
3. Checking if the authentication was received through an email link
4. Checking whether the authenticated user has the proper permissions
5. Outright denying delete actions no matter what

# Existing cloud functions
Two cloud functions have been deployed for the purposes of the film archive.

## request-film
`request-film` is very heavily used by the film archive, and it is a fundamental step in the process of authenticating and retrieving a film. This function expects three arguments to be passed in, either in the URL arguments or in the body of a POST request:

* `title`: The title of a film whose associated file is being requested. This can include the video file, script, or captions.
* `film`: The name of the file we're requesting, such as `geiger.mp4`.
* `code`: The hash of the access code that the user typed in, if applicable.

`request-film`'s job is to create an authenticated CDN link that can be used to load film files or other data. The link will work for a period of one hour after being generated. These links can be fed as source URLs to HTML5 video players.

**Note:** If you're not familiar with symmetric encryption or message authentication codes, please read the sub-section below.

The following process is applied to any storage bucket file that is being requested, whether a video file, script, or caption track.
1. Connect to Firestore and query the films collection for the matching title.
2. If the film is access-restricted, retrieve the hash of the access code from Firestore and verify it against the user's input. If they do not match, reject the request. (If you're not familiar with hashing, please read below.)
3. Calculate the current Unix timestamp and add one hour. This is the expiration time for the link being generated. A Unix timestamp is an integer number of seconds elapsed since 12:00:00 AM on January 1, 1970. (`request-film` may break on January 19, 2038, unless it is updated to use 64-bit timestamps instead.)
4. A URL to cdn.buzzstudios.org is formed using the expiration time and key name (`july2023`) as parameters.

**Example:** `https://cdn.buzzstudios.org/LunaLlena.mp4?Expires=123456789&KeyName=july2023`

5. Using the pre-configured `july2023` signing key environment variable, `request-film` produces a keyed hash digest of the above URL. This is done using the hmac and hashlib libraries.
6. The signature is appended to the end of the URL as an additional parameter. The final result is:

**Example:** `https://cdn.buzzstudios.org/LunaLlena.mp4?Expires=123456789&KeyName=july2023&Signature=a1b2c3d4e5f6g7h8`

7. This signature is returned as a field called `url` as an HTTP response. The film archive can now use this link to access the requested resources for the next hour.

The direct link to this cloud function is here: `https://us-east1-buzz-studios-7f814.cloudfunctions.net/request-film`. Note that the three required parameters can be provided as part of a GET request or a POST request. (A GET request supplies the parameters directly through the URL, such as ?name=value&name2=value2).

Fortunately for us, the Cloud CDN service takes care of all signature verification on its end, so our job is primarily to generate that signed link.

# Security and cryptography involved
If you're not familiar with some of the security and cryptography concepts that have been mentioned so far, here's a breakdown of everything relevant to the film archive.

## Hashing
Hashing is the process by which a piece of data is converted into a fixed-length "digest" that represents the original information. A key property of a hash is that the same piece of data will always result in the same hash—there is no randomness involved. However, this does not mean they are not secure—the security of a hash is derived from the fact that the space of possible hash values is orders of magnitude smaller than the space of possible inputs. For example, I can take information of any length, and passing it through a hash function will always produce a string of data that is 128 bits long (in the case of MD5).

When designing a hash function, some of the key goals involve ensuring that it is computationally difficult to determine the input message that resulted in a given hash, that is is computationally difficult to find a message whose hash matches a given other message's hash, and that it is computationally difficult to find any two messages that produce the same hash.

## Hashing for film access code authentication purposes

Imagine if you signed up for an account on a website and they stored your password in plaintext in their database, or even as an encrypted value. What happens when that database gets leaked? We should ensure that the password values stored in databases can only be used for comparison purposes—that is, when the user types their password into a login screen. 

Let's say that your password were "kidnamedfinger," and that the hash value of "kidnamedfinger" using the hash function of our choice were 1a2b3c4d5e6f. Since there are so many more messages than possible hashes, that hash could be referring to a great many different inputs that would produce the same value. With a well-designed hash function, this value is useless if I wanted to break your password with it.

However, let's say you've typed "kidnamedfinger" into the password field of the login screen. Since the same input always results in the same hash, all the website has to do to verify you is to hash your input and compare it to what's in the database. If it matches, that means your password was correct (the likelihood of accidentally typing in a colliding message is outrageously low, and basically guaranteed not to happen). And, if that hash gets stolen, it requires a significant effort to compromise the account assuming best practices have been followed.

In practice, you'll also want to be "salting" your hash inputs by adding additional data of some sort—this prevents attackers from collecting a codebook of common passwords and their associated hash values.

While the security of the access-restricted films is not particularly sensitive, we've still implemented a basic form of hashing as a best practice. You may notice that none of the film records in the database have their access codes stored in plaintext—only their hashes. When `request-film` is called upon to create a link, it can use the `bcrypt` library to perform the verification without ever even needing the plaintext form of the correct access code.

## Hashing for film access link generation

### Security goals

Hashing provides another important function for the film archive, and that's a form of security for the links to the video files and other resources kept in our storage bucket. There are three primary goals that cryptographic protocols set out to achieve:

**Authentication:** We want to be confident that messages come from who they claim to be from.\
**Integrity:** We want to ensure that messages have not been altered in transit.\
**Confidentiality:** We want to ensure that messages can only be read by their intended recipient.

In the case of generating links to our video files (remember they are stored in our storage bucket, and accessed through our CDN at `cdn.buzzstudios.org`), we're only interested in the first two. Obviously, links to video files can't be kept secret, and they don't need to be. What we want to be sure of is that the CDN will only grant access to files that `request-film` has authorized. Thus, we look to achieve authentication (the authorization truly came from `request-film`) and integrity (only the specific files that `request-film` authorized should be accessible, and changing the link to a different file won't work).

These two things can be achieved using digital signatures. In our case, we produce digital signatures in the form of HMACs—this stands for hash-based message authentication code. Say we've chosen a hash function to hash data with, but we also have the ability to provide a secret key as an input. This is where authentication comes in.

### Symmetric keys and authentication

In the case of our specific implementation, our CDN and `request-film` are each aware of a pre-configured symmetric key named `july2023`. A symmetric key is used for both encryption and decryption of a value, as opposed to asymmetric keys, which involve one encryption key and one decryption key. This key, generated by Google, is stored internally by the CDN—it is also stored as an environment variable for the `request-film` function. Symmetric keys are frequently used in this manner, where they are manually shared with each party prior to deployment—otherwise, systems often use asymmetric cryptography to derive a symmetric key for them both to use (as it is much faster to use symmetric cryptography).

Since we've manually shared this key with both parties in the process, and presumably the key has not been leaked anywhere, we can be confident that a valid digital signature produced using the `july2023` key could only have come from `request-film`. This can only be the case if we use a keyed hash.

### Message integrity

The other element of security we look to achieve using a digital signature is integrity. A digital signature is created by taking the intended message (in this case, just the link to the film file we're sending back to the archive) and taking its hash using our symmetric key. This will produce a short string of data that essentially represents the exact state of that link. Changing the link at all would have produced a different hash, but hashing the same link using the same key will always produce the same hash.

`https://cdn.buzzstudios.org/LunaLlena.mp4?Expires=123456789&KeyName=july2023`

This link is where all the important information for the CDN to grant our request is contained. The specific video file (in this example, LunaLlena.mp4) is named, and the expiration timestamp of the link and the name of the symmetric key we used are contained. `request-film` will pass this URL into a hash function using `july2023` as the key—suppose the result is `a1b2c3d4e5f6g7h8`. We then append that hash value as an additional parameter, and this becomes the final link.

`https://cdn.buzzstudios.org/LunaLlena.mp4?Expires=123456789&KeyName=july2023&Signature=a1b2c3d4e5f6g7h8`

Recall that we're not worried about confidentiality in this exchange. This link is not considered private information, nor can it ever be—it's used as the source URL for the video player on the website. What we've essentially achieved is that we've created a link that will only work for one hour, and it has been properly authorized (whether by being publicly released or having the correct access code supplied).

When this link is loaded, either in a browser tab or in the video player, an HTTP request is made to cdn.buzzstudios.org. It is now the job of the CDN to ensure that the link has not been tampered with.

Say that I saw that `request-film` generated the link above, but that I really wanted to watch Tachyon Deliverance instead. Tragically, Connor has neglected to share the access code and I cannot watch Tray Racing and the Whytgais take over the Partasian Express. I'll just take this link and change the name of the video file.

`https://cdn.buzzstudios.org/TachyonDeliverance.mp4?Expires=123456789&KeyName=july2023&Signature=a1b2c3d4e5f6g7h8`

The CDN will receive this request, and it will first save the signature and strip it off the URL. 

`https://cdn.buzzstudios.org/TachyonDeliverance.mp4?Expires=123456789&KeyName=july2023`\
`Signature: a1b2c3d4e5f6g7h8`

Before allowing access to the film, the CDN will take the `july2023` key (which has been shared with it in advance) and use it to take the hash of the signature-less URL. Since the same hash input with the same key should produce the same value, this will tell us if the link is valid or not. However, since I've changed the URL, the result will be completely different.

`Result: b3jf03j1ldkg034j`

The CDN will conclude that the link has been tampered with and reject the request. No Tachyon Deliverance for me.