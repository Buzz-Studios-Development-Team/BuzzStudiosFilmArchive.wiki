## Background
Ever wonder how websites end up being found by Google and other search engines in the first place? Search engines rely on web crawlers, also known as spiders, that browse the Internet and find websites that can be included in searches. Most public-facing websites interact with web crawlers at one point or another while they're live, and this allows them to be found via Google searches and the like. Search Engine Optimization (SEO) is the practice of improving and maintaining the information about a website that reaches these crawlers in order to drive traffic and increase visibility.

The unfortunate part is that React projects are very difficult to get properly noticed by a web crawler. The reason for this is that in a React project like the film archive, most if not all of the relevant website data is generated dynamically by JavaScript. This means that when you access the website, it first loads all of the existing resources, and only then does it execute the JavaScript that retrieves films from Firebase and produces the archive that we're familiar with. In fact, when the website's files first arrive at your browser, the website is completely empty.

Why is that? Take a look at the `public/index.html` file. You'll notice that there's pretty much nothing there aside from a single `<div>` tag with the ID `root`. Notice that in the file `index.js`, a single JavaScript command is called to render the `<App>` component in the place of the `root` div. This essentially means that what really happens when you access the website is that you receive a completely empty webpage, and only once this page has been loaded, a snippet of JavaScript executes and the entire website is generated after-the-fact.

While this may be helpful to us for making the website nice and updateable easily, it means that web crawlers will only find the empty (static) files and pretty much come up with nothing. Simple text like the intro statement can get caught by web crawlers, but more complex structures like the films get lost entirely. This is why you can't search on Google for an individual film's page—you have to access it through the website.

However, we want to make sure that our website is as robust and marketable as possible when it comes to being crawled by Internet bots. Being able to look up a film's name and see its watch page come up in the results, complete with associated information about the film and video previews, is extremely helpful. Not only this, but you'll notice that if you visit snapshots of the film archive on the Internet Archive, none of the films are even there! That won't be very helpful to anyone in the future.

This page will explain the architecture that has been put in place to ensure good practices for search engine optimization.

## Important definitions

### What are static pages?
Static webpages are the .html files that are rendered in the browser. Typically, for React projects, this involves a largely empty .html file with a `<div>` tag that gets replaced by dynamically-generated content. If you go to the homepage of the film archive, right-click, and click "View Page Source," you'll see this:

```
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8" />
    <link rel="icon" href="[/default-img.png](https://films.buzzstudios.org/default-img.png)" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta name="description" content="Film display website for Buzz Studios Filmmaking Club at Georgia Tech." />
    <link rel="apple-touch-icon" href="[/default-img.png](https://films.buzzstudios.org/default-img.png)" />
    <link rel="manifest" href="[/manifest.json](https://films.buzzstudios.org/manifest.json)" />
    <title>Buzz Studios Filmmaking Club</title>
    <script defer="defer" src="[/static/js/main.b98fbc4d.js](https://films.buzzstudios.org/static/js/main.b98fbc4d.js)"></script>
    <link href="[/static/css/main.a0751bb6.css](https://films.buzzstudios.org/static/css/main.a0751bb6.css)" rel="stylesheet">
</head>

<body><noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
</body>

</html>
```

Obviously, this doesn't even begin to scratch the surface of what actually appears on that page. The only recognizable information in this snippet is the path to the website's icon, its name (as it appears in the browser tab), and a short description. Everything else is rendered dynamically. However, this means that this is all many web crawlers will see. Some may come across the text-based intro statement that renders after the fact, but they can't reliably detect anything that comes from Firebase (like films). That's why our job is to serve static content that provides more information about films.

### What are Sitemaps?
The Sitemap protocol allows websites to standardize the way they report their available pages to search engines, thereby enabling web crawling. This is important for us because the film archive uses React Router. React Router uses URL parameters to render React components according to URL suffixes (therefore allowing /buzzingbad to map to the appropriate page) but this routing only takes place on the JavaScript side—web crawlers have no way of knowing all of the possible pages, especially because React Router only operates in general terms. That's to say that `films.buzzstudios.org/buzzingbad` doesn't actually route to a page—in JavaScript, the WatchPage component pulls "buzzingbad" out of the URL and uses it to search the database for the matching film. It's not a proper "page" in its own right. Later, we'll discuss how we construct a Sitemap to point to all of the possible pages in a single file that can be accessed by bots.

### What is robots.txt?
Most modern websites have a simple file called `robots.txt`. These files can be used to provide pointers to web crawling bots, or forbid them from accessing certain resources. In our `robots.txt` file, we help out these bots by pointing out where our sitemap is located. This allows them to scour the sitemap for available pages and their metadata. The file is only three lines long, but the third line is most important: that's where we specify the direct link to the sitemap.

### What is firebase.json?
The `firebase.json` file is what handles immediate routing needs for the web project. It's the first step in facilitating React's rendering in the first place—by directing the web server to render the base `index.html` file, the necessary JavaScript can come into play immediately after. Some expansions have been made to this file to accomplish our static page goals—more on that soon.

## New cloud functions
A few important cloud functions have been created in order to facilitate the generation of static pages. Here's a breakdown.

### generate-static-film-page
This function is unique among the other cloud functions that we've created in that it uses an Eventarc trigger (viewable under the Triggers tab). You'll see that it's connected to Firestore, and it's configured to fire whenever any document in the `films` collection is created or updated. The idea is that any time a new film is added or new metadata is added to an existing one, we need to generate a small .html file that will help provide metadata to web crawlers.

The Jinja library is used for templating in an HTML file, allowing us to easily generate customized versions from the same basic structure.

<details>
<summary>Expand this block to see the full template</summary>

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="/default-img.png" />
    <link rel="manifest" href="/manifest.json" />
    <link rel="canonical" href="https://films.buzzstudios.org/{{film_id}}" />
    <meta name="theme-color" content="#000000" />
    <meta
      name="description"
      content="Watch {{film_title}} by {{film_director}} and Buzz Studios Filmmaking Club at Georgia Tech."
    />

    <title>Watch {{ film_title }} – Buzz Studios Film Archive</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta property="og:title" content="{{ film_title }} – Buzz Studios Film Archive">
    <meta property="og:description" content="{{ film_synopsis }}">
    <meta property="og:image" content="{{ thumbnail_url }}">
    <meta property="og:type" content="video.movie">
    <meta property="og:url" content="https://films.buzzstudios.org/{{ film_id }}">
    <meta property="og:site_name" content="Buzz Studios Film Archive">
    <meta property="og:locale" content="en_US">

    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="{{ film_title }}">
    <meta name="twitter:description" content="{{ film_synopsis }}">
    <meta name="twitter:image" content="{{ thumbnail_url }}">

    {{css_tag}}

    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "Movie",
        "name": "{{ film_title }}",
        "description": "{{ film_synopsis }}",
        "datePublished": "{{ film_release }}",
        "director": {
            "@type": "Person",
            "name": "{{ film_director }}"
        },
        "actor": [
            {% for actor in film_stars_array %}
            {
                "@type": "Person",
                "name": {{actor|tojson}}
            }{% if not loop.last %},{% endif %}
            {% endfor %}
        ],
        "thumbnailUrl": "{{thumbnail_url}}",
        "image": "{{thumbnail_url}}",
        "url": "https://films.buzzstudios.org/{{film_id}}",
        "potentialAction": {
            "@type": "WatchAction",
            "target": {
                "@type": "EntryPoint",
                "urlTemplate": "https://films.buzzstudios.org/{{film_id}}",
                "actionPlatform": [
                    "http://schema.org/DesktopWebPlatform",
                    "http://schema.org/MobileWebPlatform"
                ]
            }
        }
    }
    </script>

    {% if video_url != "unavailable" %}
    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "VideoObject",
        "name": "{{film_title}}",
        "description": "{{film_synopsis}}",
        "thumbnailUrl": "{{thumbnail_url}}",
        "uploadDate": "{{film_release}}",
        "contentUrl": "{{video_url}}"
    }
    </script>
    {% endif %}
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
    {{ script_tag }}
  </body>
</html>
```

</details>

This file is modeled after the base `index.html` that React renders into, with a few important additions that are personalized for each film. Some highlights:

* The link to the watch page is included as the `canonical` link element.
* The description for the page includes the film's title and director, informing what appears on search engines and website previews.
* The title of the page is specific to the film (in the `<title>` element, where the film title is mentioned).
* The tags prefixed with `og:` are part of the OpenGraph protocol, which is what produces informative website previews (like the ones that appear in Discord when you send a link). We've included the film's title, synopsis, type (specifying that it's a movie), URL to the watch page, site name, and a URL for the thumbnail.
* Below that, additional tags are included for Twitter to easily render previews using the same information.
* Finally, the scripts embedded in the `body` tag render out JSON objects following the Movie and VideoObject schemas defined by `schema.org`. This includes rich information about the film, including a rough publication date, the top-billed actors, and information about the location of the film that helps browsers guide users to them.

The last thing that needs to be passed in is the consolidated styling and JavaScript files that are generated when the project is built. When `npm run build` is run prior to deployment, all JavaScript and styling are compiled into individual files with a unique build hash added to their file names. These files are then pointed to in the `asset-manifest.json` file. You can actually view that for yourself by visiting `films.buzzstudios.org/asset-manifest.json`.

In order to fully integrate this html file with the resources it needs, we just need to add a `<link>` element that points to the built css file as a stylesheet, as well as a script that uses the built JavaScript file as a source. This will cause all of the React scripts to run appropriately and produce the full form of the website. Thus, this function undergoes the following steps:

1. Pulls in the metadata of the film document that's been interacted with (i.e. created or updated).
2. Makes the thumbnail file of the film publicly accessible and sets aside the URL needed to directly access it from Cloud Storage.
3. Splits up the "Starring" field into an array of actor names.
4. Using a web request, pulls in the asset manifest file and sets aside the names of the js and css files needed to render React.
5. Checks to see if a sitemap exists. If not, it creates a new one as an XML tree.
6. Checks to see if the sitemap already contains the same film. If so, it gets removed so we can add the updated data in its place.
7. Forms a new sitemap entry for the film using the video namespace for added detail.
8. If the film is publicly released, the film file is made public and its permanent URL is pulled (bypassing the CDN). This information is used to add additional details about the film using the video namespace for sitemaps.
9. If the film is unavailable or restricted, no video information is exposed (thus keeping them secure).
10. The new sitemap entry is written to the existing sitemap tree.
11. Using all of the available metadata and build file information, a new html file is created using the template. This is then uploaded to the /static_pages folder of the storage bucket under the name "{film_id}.html".
12. The new sitemap is uploaded to the storage bucket with cache control headers prohibiting caching by browsers (thus allowing updates to be propagated immediately).

This function will run automatically in the background whenever necessary to reflect new film updates.

### serve-static-page
This function is used in conjunction with our Firebase hosting rules, which will be discussed in the next section. This is a standard HTTP-triggered function. When a user accesses a film URL, such as `films.buzzstudios.org/rulesofimprov`, this function is called automatically. It then takes the ID of the film from the URL, looks up its static page (generated by the above function), downloads it, and returns the HTML content of the page as an HTTP response. This essentially allows files that live within storage buckets, such as the files generated upon film updates, to be rendered as though they were static files living within the project directory itself. More on why that matters in the Firebase section!

### serve-sitemap
This function does largely the same thing, except it returns the contents of the sitemap as XML data. This will simply look up the file `static_pages/site_map.xml` in the storage bucket and download its contents, providing an HTTP response with all the contents of the sitemap.

## Firebase hosting rules
The final stage in configuring this pipeline from generated static page to dynamically-rendered content is the Firebase hosting rules. This JSON file is fairly simple, but the most improtant section is the array keyed `rewrites`. This allows us to declare all of the possible URL routes and which html files will be rendered as a result. Note that this is different than React Router, which renders JavaScript components after the fact! While React Router simply renders different components (determined by the URL) into a single, unchanging, static index.html file, Firebase hosting rules allow us to get more creative before React even kicks in.

The first thing we do is set aside the `admin` and `myfilms` routes, since they are reserved for the admin controls. We isolate these specific paths and direct them to render the existing `index.html` file that React normally uses. React will then render the admin page components into that file, and all will work as normal.

<details>
<summary>Routing rules reserving /admin and /myfilms</summary>

```
{
    "source": "/admin",
    "destination": "/index.html"
},
{
    "source": "/myfilms",
    "destination": "/index.html"
}
```
</details>

The next part is where we start to get a little fancier. The next thing we want to check for is whether a bot is looking for a sitemap. Since there's only one xml file in the entire project that anyone would care about, we just set a wildcard dictating that any URL with a .xml extension on the end will cause the sitemap to be requested.

```
{
     "source": "/**.xml",
     "run": {
         "region": "us-central1",
         "serviceId": "serve-sitemap"
     }
}
```

We then specify that any other URL suffix should be directed to the `serve-static-page` function.

```
{
     "source": "/**",
     "run": {
         "region": "us-central1",
         "serviceId": "serve-static-page"
     }
}
```

Note that instead of `destination`, the key is now `run`. We've provided the hosting region for the Cloud Run functions (which has to be us-central1 for this to work), as well as the function's name. Now, instead of looking to inject the contents of a local file like `index.html`, Firebase will send a request to the function in question and take the html/xml content of its response, making that what gets built instead. Keep in mind that all of this is taking place at the static stage, not the dynamic stage like React. We've essentially just used a cloud-hosted html file as the starting point for the page the user has requested instead of a local file.

Lastly, we specify that any other requests should just render the local `index.html` like normal.

```
{
     "source": "**",
     "destination": "/index.html"
}
```

Why is this important?

Recall that these `index.html` and generated static html files contain a script tag with a source of the pre-built React script. When this script is run, the root div is overwritten with the generated React content as expected. The caveat is that when we generated those static pages for each film, we included a bunch of very useful information for site crawlers to find in the metadata tags. All of these tags will be present in the static form of the file, and React will render the website on top of it. We've essentially created a different html starting point for every single film!

Now, if you visit a film page like `films.buzzstudios.org/` and click "View Page Source," you'll see a rich body of information that doesn't physically appear on the page, but is ripe for the picking for web crawling bots.

<details>
<summary>A static film page with injected metadata</summary>

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="[/default-img.png](https://films.buzzstudios.org/default-img.png)" />
    <link rel="manifest" href="[/manifest.json](https://films.buzzstudios.org/manifest.json)" />
    <link rel="canonical" href="https://films.buzzstudios.org/theylive" />
    <meta name="theme-color" content="#000000" />
    <meta
      name="description"
      content="Watch They Live by Delaney McGowan and Buzz Studios Filmmaking Club at Georgia Tech."
    />

    <title>Watch They Live – Buzz Studios Film Archive</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta property="og:title" content="They Live – Buzz Studios Film Archive">
    <meta property="og:description" content="When working class college student Jay Nada is presented with the opportunity to join a 'resistance' she blows it off as a scam. But a mysterious pair of sunglasses changes her outlook, and life, forever.">
    <meta property="og:image" content="https://storage.googleapis.com/buzz-studios-7f814.appspot.com/theylive-thumbnail-1731851813880.png">
    <meta property="og:type" content="video.movie">
    <meta property="og:url" content="https://films.buzzstudios.org/theylive">
    <meta property="og:site_name" content="Buzz Studios Film Archive">
    <meta property="og:locale" content="en_US">

    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="They Live">
    <meta name="twitter:description" content="When working class college student Jay Nada is presented with the opportunity to join a 'resistance' she blows it off as a scam. But a mysterious pair of sunglasses changes her outlook, and life, forever.">
    <meta name="twitter:image" content="https://storage.googleapis.com/buzz-studios-7f814.appspot.com/theylive-thumbnail-1731851813880.png">

    <link href="[/static/css/main.a0751bb6.css](https://films.buzzstudios.org/static/css/main.a0751bb6.css)" rel="stylesheet">

    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "Movie",
        "name": "They Live",
        "description": "When working class college student Jay Nada is presented with the opportunity to join a 'resistance' she blows it off as a scam. But a mysterious pair of sunglasses changes her outlook, and life, forever.",
        "datePublished": "2025-01-01",
        "director": {
            "@type": "Person",
            "name": "Delaney McGowan"
        },
        "actor": [
            
            {
                "@type": "Person",
                "name": "Samantha Mitchell"
            },
            
            {
                "@type": "Person",
                "name": "Jeff Williams"
            },
            
            {
                "@type": "Person",
                "name": "Will Muller"
            }
            
        ],
        "thumbnailUrl": "https://storage.googleapis.com/buzz-studios-7f814.appspot.com/theylive-thumbnail-1731851813880.png",
        "image": "https://storage.googleapis.com/buzz-studios-7f814.appspot.com/theylive-thumbnail-1731851813880.png",
        "url": "https://films.buzzstudios.org/theylive",
        "potentialAction": {
            "@type": "WatchAction",
            "target": {
                "@type": "EntryPoint",
                "urlTemplate": "https://films.buzzstudios.org/theylive",
                "actionPlatform": [
                    "http://schema.org/DesktopWebPlatform",
                    "http://schema.org/MobileWebPlatform"
                ]
            }
        }
    }
    </script>

    
    <script type="application/ld+json">
    {
        "@context": "https://schema.org",
        "@type": "VideoObject",
        "name": "They Live",
        "description": "When working class college student Jay Nada is presented with the opportunity to join a 'resistance' she blows it off as a scam. But a mysterious pair of sunglasses changes her outlook, and life, forever.",
        "thumbnailUrl": "https://storage.googleapis.com/buzz-studios-7f814.appspot.com/theylive-thumbnail-1731851813880.png",
        "uploadDate": "2025-01-01",
        "contentUrl": "https://storage.googleapis.com/buzz-studios-7f814.appspot.com/theylive-1744898155274.mp4"
    }
    </script>
    
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
    <script src="[/static/js/main.b98fbc4d.js](https://films.buzzstudios.org/static/js/main.b98fbc4d.js)" defer></script>
  </body>
</html>
```
</details>

The mere fact that this information is now so easily accessed is massively beneficial for us. Before, all of this information only lived in Firestore, and bots would not normally be able to access it.

## Putting it all together
At this point, we've achieved the following:
* Individualized static pages with rich metadata are generated every time a film changes
* Firebase knows how to retrieve these static pages and render our dynamic content into them

We now rely on the Sitemap to cleanly report the existence of every single one of these pages to bots that visit our website.

When the static pages are generated, a new `<url>` tag is created for each one. This means that our Sitemap should include a `<url>` tag for every single film on the website. Here's an example of what that looks like:

```
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:video="http://www.google.com/schemas/sitemap-video/1.1">
   <url>
      <loc>https://films.buzzstudios.org/abundance</loc>
      <lastmod>2025-05-19</lastmod>
   </url>
   <url>
      <loc>https://films.buzzstudios.org/alaicr</loc>
      <lastmod>2025-05-19</lastmod>
      <video:video>
         <video:thumbnail_loc>https://storage.googleapis.com/buzz-studios-7f814.appspot.com/alaicr-thumbnail-1688446710611.png</video:thumbnail_loc>
         <video:title>As Long As I Can Remember</video:title>
         <video:description>While celebrating his birthday, Eric realizes that how he feels about his best friend is different than he once thought.</video:description>
         <video:content_loc>https://storage.googleapis.com/buzz-studios-7f814.appspot.com/alaicr.mp4</video:content_loc>
      </video:video>
   </url>
   <url>
      <loc>https://films.buzzstudios.org/allthatishuman</loc>
      <lastmod>2025-05-19</lastmod>
      <video:video>
         <video:thumbnail_loc>https://storage.googleapis.com/buzz-studios-7f814.appspot.com/allthatishuman-thumbnail-1688499512814.png</video:thumbnail_loc>
         <video:title>All That Is Human</video:title>
         <video:description>"All That Is Human" explores the nature of humanity and human sexuality in a desolate and isolated future where interaction is mediated entirely through cyberspace and the very nature of human instincts are lost.</video:description>
         <video:content_loc>https://storage.googleapis.com/buzz-studios-7f814.appspot.com/allthatishuman.mp4</video:content_loc>
      </video:video>
   </url>
</urlset>
```

Using the sitemap and sitemap-video namespaces developed by Google, we've created a file compliant with the Sitemap standards. All films have their locations listed, plus their date of last modification, and publicly-released films include additional information that helps inform bots that a video lives on that page, including a content location to prove the existence of each video.

In the `robots.txt` file, we provide a helpful hint for these bots to find our sitemap file.

```
# https://www.robotstxt.org/robotstxt.html
User-agent: *
Disallow:
Sitemap: https://storage.googleapis.com/buzz-studios-7f814.appspot.com/static_pages/site_map.xml
```

This link is the permanent link of the sitemap file in Google Cloud Storage, though we could also use the `films.buzzstudios.org/site_map.xml` endpoint if we wanted to.

Now, any bot visiting our website can find this link, visit the Sitemap, index every page listed there, and find detailed video/movie information on each one. Once enough web crawlers have reached these pages, individual films will start to become accessible from Google searches!