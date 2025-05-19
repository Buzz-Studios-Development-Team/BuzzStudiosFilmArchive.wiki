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