# Background
This page will detail the process by which individual films are made available as distinct webpages that are searchable on search engines such as Google.

Search engine results are curated by legions of bots that are made to "crawl" pages on the Internet, leading to the term "spider." The job of the spider is to access a website, visit all of the pages it can find on that website, ascertain useful information about that website, and report back to their search engines in order to create results. The process of a spider discovering a page and making it available for search is known as indexing.

Search engine optimization (SEO) is the practice of maximizing the visibility of a website for business purposes. SEO is a commercial field in its own right, with many firms specializing in the art of exposing websites to the largest amount of users as possible. While the purposes of the Buzz Studios Film Archive do not require driving large amounts of web traffic, following best practices and processes for exposing the website's content is helpful for the club's modest business and promotional needs.

## Website setup pre-2025 and why it was suboptimal
In order to understand the changes that were made to provide a base level of SEO for the film archive, it's important to understand the relationship between React, the JavaScript library used by the website, and the actual webpages (.html files) that the film archive serves.

Recall that HTML, CSS, and JavaScript work in tandem to produce the visible and interactive result of essentially all World Wide Web projects. HTML files define the hierarchical setup of individual elements on a page, CSS provides stylistic guidelines to the browser for these elements, and JavaScript dynamically modifies the existing structure to provide more robust user experiences.

React, as a modern JavaScript library, has the stated goal of allowing the development of user interfaces that are as modular and reusable as possible. As a result, in many React projects, most if not all of the HTML content of a given page is injected after loading by JavaScript files.

The Buzz Studios Film Archive, along with many other React projects out there, is an example of a **single-page application**. A question you may be asking—how can the film archive be a single page application when there are so many different pages for each film? The answer is that this is all an illusion.

If you take a look at the file `build/index.html` in the website's files, you'll see the following.

```
<!doctype html>
<html lang="en">

<head>
    <meta charset="utf-8" />
    <link rel="icon" href="/default-img.png" />
    <meta name="viewport" content="width=device-width,initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta name="description" content="Film display website for Buzz Studios Filmmaking Club at Georgia Tech." />
    <link rel="apple-touch-icon" href="/default-img.png" />
    <link rel="manifest" href="/manifest.json" />
    <title>Buzz Studios Filmmaking Club</title>
    <script defer="defer" src="/static/js/main.f34c2c29.js"></script>
    <link href="/static/css/main.a0751bb6.css" rel="stylesheet">
</head>

<body><noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
</body>

</html>
```

Counterintuitively, until static site generation was deployed for the film archive, this was the only webpage on the entire website. Not only is there only one webpage, but there isn't any meaningful content on it at all.

An important characteristic of React is that its operation heavily revolves around the concept of *state*. Webpages often have many different components working in tandem with one another, and small actions can lead to major changes in appearance for the user. React looks to optimize this process by causing components to automatically refresh themselves when their states are modified, and it does so by only re-rendering elements that have changed.

Opening the `src/App.js` file will reveal the following code.

```
const App = () => {
  return (
    <>
        <BrowserRouter>
          <Routes>
            <Route path="/" element={<HomePage />}/>
            <Route path="/:id" element={<WatchPage />}/>
            <Route path="/admin" element={<AdminLogin />}/>
            <Route path="/myfilms" element={<AdminPage />}/>
          </Routes>
        </BrowserRouter>
    </>
  )
};

export default App;
```

This is where the trick of React comes in when it comes to creating a website that is only composed of one page but gives the appearance of having dozens of them. `BrowserRouter` is a component provided by the `react-router-dom` library. The job of `BrowserRouter` is to examine the resource path in the URL used to access the website and render different components according to where the user has navigated. 

What you'll find if you continue down this hierarchy of components is that the entire website's content is encapsulated in each of these four components: `HomePage`, `WatchPage`, `AdminLogin`, and `AdminPage`. These are not truly pages at all, but simply JavaScript files that produce complex HTML snippets that resemble distinct pages. Since this `App` component is the top-level component rendered in the project, any change to the URL will re-render the entire page, giving the appearance of accessing a new webpage.

When the command `npm run build` is run prior to deployment, all of the website's React JavaScript content is packaged into a single file, whose name is punctuated with a unique hash. The same thing happens with all of the CSS styling information across all files linked by different components. These two lines are then placed in the `index.html` file.

```
<script defer="defer" src="/static/js/main.f34c2c29.js"></script>
<link href="/static/css/main.a0751bb6.css" rel="stylesheet">
```

In just two lines, the lone webpage on the website has been given the instructions to render a vastly large JavaScript file that will dynamically inject an entire website's worth of HTML into the document object model.

### Why this caused problems
Many modern web frameworks are somewhat advanced for web spiders considering the sheer number of pages that spiders need to be able to visit in a short timeframe. Many crawlers do not execute JavaScript on pages, or only do so in a minimal manner. Furthermore, single-page applications are something of a foreign concept to web crawlers, who are searching for truly distinct web pages to serve.

You may have noticed that Discord/social media embeds for the website in the past, regardless of what page was linked, would only display the name of the title and the generic "Film display website" description. This is because the only basis for information that many web crawlers had in the first place was just that bare-bones `index.html` file. This doesn't give crawlers much to work with.

### Breaking down the solution
1. Each film page should have its own static .html file to use as a starting point. 
2. These files should be individualized to each film and provide useful information, such as the film's title, director, and synopsis.
3. These files should obviously represent video watch pages regardless of whether JavaScript runs.
4. Web crawlers should have an easy way to find these pages using standardized methods.

The remainder of this document will break down how each of these goals are achieved.

# Implementation: Static page and sitemap generation

Our first goal is to effectively prevent the Buzz Studios Film Archive from being a single-page application. This method has its benefits for certain applications, but when we want to individualize each film and make them discoverable on their own, we'll need more than just one page to hydrate our React content into.

Of course, an easy solution for a website with a consistent number of pages is to have separate .html files in the file structure for each page. This is standard for websites that are simpler in nature (for example, websites that remain the same consistently and have separate pages with distinct use cases, such as an about page and a contact page). The problem here is that at any time, a user can upload a new film to the film archive, modify an existing one, or remove one entirely. In order to achieve goal number two, we'll need these files to be created automatically.

The way we do this is using one of our best friends—a Google Cloud Run function. While most of the functions we've designed for the film archive are triggered by HTTP requests and pull their input parameters from the request body, this is not the only way a cloud function can be used. In fact, if you look at the "Triggers" tab for any cloud function, you can see that a myriad of different triggers can be applied, and usage data is displayed for each one.

## generate-static-film-page

### Event trigger
`generate-static-film-page`, which we'll call GSFP for short, is a cloud function that is designed specifically to be triggered by Firestore. Note the Eventarc trigger listed under GSFP's Triggers tab—it lists Cloud Firestore as the event provider, and `google.cloud.firestore.document.v1.written` as the event type. This event is triggered whenever any applicable database record is created, modified, or deleted. A pretty versatile and wide-ranging event type, I'd say.

Now, we can still localize the reach of this trigger a little bit. Obviously, it should not matter to GSFP if a new user is added to the users collection. GSFP's job is to act whenever a film has been dealt with using the admin controls. Therefore, we set the following two filters in the trigger settings:

| Attribute 1 | Operator 1   | Attribute value 1 |
|-------------|--------------|-------------------|
| database    | Equal        | (default)         |
| document    | Path pattern | films/{film}      |

The `database` attribute refers to the Firestore database. In our case, there's only one. Not much to see there.

The `document` attribute is more important. We use this row to tell the event trigger that we only care when an individual document within the collection called `films` is written to. The `{film}` part of the path is a wildcard—it means that any document that lives inside the `films` collection is fair game. Non-relational databases like Firestore use paths like this to identify data—examples include `films/geiger`, `actors/gibberishidhere`, etc.

### High-level overview
The steps that we expect GSFP to follow are below.

1. Identify the film that's been modified and extract its relevant data.
2. Identify whether the film is in an indexable category (i.e. bonus films are currently ignored for indexing).
3. Form a descriptive tagline for the film's page using the film's title and director(s).
4. Access Google Cloud Storage and make the film's thumbnail accessible to the Internet.
5. Access the deployed website's asset manifest and find the build hashes of the React JavaScript file and the styling file.
6. Pass all of the information for the film into an HTML template to generate the text content of a static page.
7. Write the static page to a temporary file in the cloud function's container.
8. Upload the static page to the Google Cloud Storage bucket in a subdirectory called static_pages.

Keep in mind that this function will often be run concurrently for several different films.

### Required libraries
- `jinja2` — This is a templating library that allows us to easily pass unique parameters into a prewritten file template.
- `google-cloud-storage` — Needed to access Google Cloud Storage and upload files.
- `firebase_admin` — This is used to connect to Firestore and make queries.
- `requests` — This allows the cloud function to make web requests.
- `cloudevents` — Used to manage event triggers.

### Template overview

This section will break down the content of every static .html file that is created by GSFP.

Note that the double curly brace tags (e.g. `{{ film_id }})`) allow variables passed into the templating library to be substituted into the template file. Furthermore, blocks of HTML can be inserted conditionally by wrapping them in Jinja2 `if` tags, which take the form `{% if condition %}{% endif %}`. This template file is stored as `template.html` as a local file in GSFP's file structure.

#### Meta tags and canonical URL

```
<meta charset="utf-8" />
<link rel="icon" href="/default-img.png" />
<link rel="manifest" href="/manifest.json" />
<meta name="theme-color" content="#000000" />
<title>Watch {{ film_title }} – Buzz Studios Film Archive</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

{% if film_id != "404" %}
<link rel="canonical" href="https://films.buzzstudios.org/{{film_id}}" />
<meta
  name="description"
  content="{{film_desc}}"
/>
```

This first section establishes the basic page metadata that assists in getting this file recognized as a unique webpage. Firstly, the `<title>` tag, which decides the text that appears in the tab shortcut atop the browser window, is personalized to the individual film in a business-friendly manner.

Example Content: `Watch The Rules of Improv — Buzz Studios Film Archive`

The second, and most important tag unique to the page, is the canonical URL for the page, which is enclosed in a `<link>` tag. The purpose of a canonical link tag is to make it absolutely unambiguous to crawlers and browsers what the true URL for the page being generated is. If GSFP is generating a static page for Canned, the canonical URL is `films.buzzstudios.org/canned`, end of story. Anything else is a different page. (While this may seem obvious, bots are not always privy to this. At the time of writing, half of all films are not yet indexed because they lacked canonical URLs and were collectively misidentified as aliases for The Human Contrition's watch page.)

Lastly, the `<meta>` tag labeled "description" provides the preview text of the page that appears in a search result preview.

Example Content: `Watch The Rules of Improv by Phillip Porter and Buzz Studios Filmmaking Club at Georgia Tech.`

Short enough to fit into a small description, but more business-friendly than the page title.

#### OpenGraph and Twitter cards

```
<meta property="og:title" content="{{ film_title }} – Buzz Studios Film Archive">
<meta property="og:description" content="{{ film_synopsis }}">
<meta property="og:image" content="{{ thumbnail_url }}">
<meta property="og:type" content="video.movie">
<meta property="og:url" content="https://films.buzzstudios.org/{{ film_id }}">
<meta property="og:site_name" content="Buzz Studios Film Archive">
<meta property="og:locale" content="en_US">
<meta property="og:logo" content="https://storage.googleapis.com/buzz-studios-7f814.appspot.com/logo.png" />
```

These tags fulfill an important promotional need—these are the tags that enable OpenGraph functionality. OpenGraph is the protocol that allows for informational cards for webpages to appear in social media applications. Ever paste a link to a website in Discord and see a big preview of the website, complete with a thumbnail and description turn up? That's what these tags enable.

In order to make them inviting and eye-catching, we make sure the OpenGraph tags contain the following:
- An elegant, inviting, business-friendly page title
- The full synopsis of the film
- A link to the film's thumbnail for visual enrichment
- An indicator that this link is for a movie
- The canonical URL of the page
- The name of the hosting website
- The locale of the website and its content
- The club's logo, which is stored in Google Cloud Storage

```
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="{{ film_title }}">
<meta name="twitter:description" content="{{ film_synopsis }}">
<meta name="twitter:image" content="{{ thumbnail_url }}">
{% endif %}
````

These last four tags allow for integration with Twitter's system for rich detail cards. Between the OpenGraph and Twitter standards, a large number of social media platforms are covered by this functionality.

The endif tag at the end of this snippet closes out the conditional block opened by the above if tag checking if the film ID is not "404." This is necessary because "404" is technically the ID of a film record called "404 Not Found" that does not appear in search results, and it should not be considered to be a page with a canonical URL. Thus, in 99.9% of times this function is run, the OpenGraph and Twitter tags will be included.

#### Movie and VideoObject schemas

The next vital step into forming a rich static page is using the JSON-LD (Linked Data) standard to inform search engines of the most important information about each page, as generally as the page's role as a watch page for a short film and as specifically as the name of the director.

```
<script type="application/ld+json">
{
    "@context": "https://schema.org",
    "@type": "Movie",
    "name": "{{ film_title }}",
    "description": "{{ film_synopsis }}",
    "datePublished": "{{ film_release }}",
    "director": [
        {% for director in film_director %}{
            "@type": "Person",
            "name": {{director|tojson}}
        }{% if not loop.last %},{% endif %}{% endfor %}
    ],
    "actor": [
        {% for actor in film_stars_array %}{
            "@type": "Person",
            "name": {{actor|tojson}}
        }{% if not loop.last %},{% endif %}{% endfor %}
    ],
    "image": "{{thumbnail_url}}",
    "url": "https://films.buzzstudios.org/{{film_id}}",
    "potentialAction": {
        "@type": "{% if video_url == "unavailable" %}ViewAction{% else %}WatchAction{% endif %}",
        "target": "https://films.buzzstudios.org/{{film_id}}"
    },
    {% if video_url != "unavailable" %}"video": {
        "@type": "VideoObject",
        "name": "{{film_title}}",
        "description": "{{film_synopsis}}",
        "thumbnailUrl": "{{thumbnail_url}}",
        "uploadDate": "{{film_release}}T00:00:00Z",
        "contentUrl": "{{video_url}}"
    },{% endif %}
    "publisher": {
        "@type": "Organization",
        "name": "Buzz Studios Filmmaking Club",
        "logo": {
            "@type": "ImageObject",
            "url": "https://storage.googleapis.com/buzz-studios-7f814.appspot.com/logo.png"
        }
    }
}
</script>
```

This information is enclosed in a script tag with a special attribute indicating that this data is to be interpreted as page data under the JSON+LD standard. Schema.org, which publishes standards for how different types of page content should be encoded in JSON+LD for maximum discoverability, provides a specification called Movie that we have integrated into each static page. As you can see, all of these informational fields are populated by values pulled directly from Firestore when a film record is modified. 

Some information comes through unmodified (such as the film title), while other fields, such as datePublished, are approximated. For example, any given film's listed release date is a function of the semester in which it was produced. A film produced in Spring 2022 will be given a release date of May 1, 2022, a film produced in Summer 2022 a release date of August 1, 2022, and a film produced in Fall 2022 a release date of January 1, 2023. Developers may opt to include information about release dates in Firestore at a later date, but this will require additional work.

The primary image of the page is given the value of the film's thumbnail, which can be accessed from a public-facing link straight from Google Cloud Storage. While films are only to be accessed through the CDN for cost-effectiveness and access control purposes, thumbnails are much less taxing on either of these considerations.

The potentialAction key allows search engines to be informed of what users can expect to do once they have accessed the page. Released films, where a film will load immediately for viewing without user intervention, are given a "WatchAction" type with a target link of the page's canonical URL. Unreleased or restricted films are instead designated ViewAction, indicating that their content is more informational in nature.

Lastly, assuming the film is released and ready for viewing, a VideoObject tag is added under the video key. VideoObject is a standard that comes directly from Google, and it allows crawlers to easily recognize specific videos that appear on webpages. Some of the video metadata is redundantly reported here for Google's own video indexing purposes. Note that the indexing of pages versus videos are processes distinct from one another, and in many cases a page can be indexed without its accompanying video being considered indexed as well. This is the focus of ongoing optimization.

Lastly, publisher information is included—the metadata specifies that this content originates from an organization by the name Buzz Studios Filmmaking Club, with the club's bee logo supplied for informational completeness.

#### HTML content

The last stage in forming a static film page is including a snippet of static HTML that resembles a standard Buzz Studios Film Archive film page. While we expect all of this HTML within the `root` `<div>` tag to be replaced when React loads in, we want it to be clear to crawlers what these pages actually are, even if JavaScript never runs in the first place. Thus, an empty HTML file, even one that gets filled in by React, is unideal.

In order to generate this basic form of a watch page, we include a `<style>` tag with all of the relevant styling information normally applied to watch page components, and we finally include the necessary HTML right there in the `root` tag.

```
<body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root">
        
        <div class="header">
            <div style='display: flex; align-items: center; flex-direction: column;'>
                <img src="{{logo_url}}" alt="Buzz Studios Filmmaking Club" />
            </div>
        </div>
        <br><br>
        <div class="watch-page">

            {% if video_url == "unavailable" %}<div class="coming-soon">
                <p class="cs"><b>Restricted</b></p>
            </div>{% endif %}

            {% if video_url != "unavailable" %}<div class="video-container">
                <video cross-origin='anonymous' plays-inline controls controls-list="nodownload" class="player">
                    <source src="https://films.buzzstudios.org/videos/{{film_id}}">
                </video>
            </div>{% endif %}

            <div class="info-box">
                <strong>
                    <p class="title">{{film_title}}</p>
                </strong>

                <p class="subheading">Directed by {{dir_string}}</p>
                <p class="subheading">Starring {{film_stars}}</p><br>
                <p class="synopsis">{{film_synopsis}}</p>  
            </div>
        </div>

    </div>
    {{ script_tag }}
</body>
```

If you copy and paste one of these files into a basic text editor, save it as a .html file, and open it in a browser, you'll see what looks exactly like the normal Buzz Studios Film Archive watch page minus a few of the bells and whistles. Now, it is clear to a crawler that the static form of the page includes a video player and metadata information about the film, just as any true watch page should.

#### Asset linkage

The last and most important step in creating a static watch page is linking the pre-compiled styling and JavaScript information that allows React to work properly. Without linking assets, the page will remain static and will lack many of the features that the film archive's watch page provides, and it will not connect to Firestore to update its information in real time (though assuming the event trigger is set up properly, this shouldn't result in any discrepancies).

When the React build sequence is run after the user executes `npm run build`, all of the JavaScript the user has written is packaged into a single file called `main.[hash].js`. The same thing happens with all of the .css styling information, which is packaged into a file called `main.[hash].css`. The hash is different every time the project is built, and the JS and CSS files each are given different hashes. This allows for the immediate invalidation of outdated files—the website should only execute the files that represent the most recent form of the project. These files are stored in a subdirectory where the base `index.html` file lives.

Typically, CSS in a web project is linked to HTML files using a `<link>` tag, with a `rel` attribute of "stylesheet." As long as the HTML file has a working link to where the CSS file is, it will be able to make use of all the defined styles. Packaging it all into one file makes this easy—in order to access the styling information it needs, the static page only needs the following line:

`<link href="main.[hash].css" rel="stylesheet">`

Likewise, considering that React is really just the sum of a very large amount of JavaScript packaged into one file, giving our static page the ability to access and execute that JavaScript will cause React to properly update the page and behave in the way we would expect, dynamically re-rendering relevant portions of the page to create a user-friendly UI. We can do that by adding the following tag:

`<script src="main.[hash].js" defer></script>`

The issue is that the hashes will be different every time, and the static pages are not generated as part of the website's build sequence—they are simply a behavior we have linked to the update of a Firestore record. Thus, we can't just hardcode the names of the JS or CSS values, because as soon as `firebase deploy` gets run, the static files will fail to bring in any styling or scripting information.

This is where the asset manifest comes in. The asset manifest is a .json file that is updated automatically by React when it gets built. This file lives in the same directory as the base `index.html` file and it looks something like the following.

```
{
  "files": {
    "main.css": "/static/css/main.a0751bb6.css",
    "main.js": "/static/js/main.f7013392.js",
    "static/js/787.ebc7c8e2.chunk.js": "/static/js/787.ebc7c8e2.chunk.js",
    "static/media/default-img.png": "/static/media/default-img.f18c7bfb09ff8446ecd2.png",
    "static/media/IMDb_Logo_Alt_Rectangle_White.png": "/static/media/IMDb_Logo_Alt_Rectangle_White.b9418a9c6cb924596af8.png",
    "index.html": "/index.html",
    "main.a0751bb6.css.map": "/static/css/main.a0751bb6.css.map",
    "main.f7013392.js.map": "/static/js/main.f7013392.js.map",
    "787.ebc7c8e2.chunk.js.map": "/static/js/787.ebc7c8e2.chunk.js.map"
  },
  "entrypoints": [
    "static/css/main.a0751bb6.css",
    "static/js/main.f7013392.js"
  ]
}
```

As you can see as part of the `files` dictionary and the keys of `main.css` and `main.js`, we can determine the value of these hashes with relative ease. We can even grab the link to the Buzz Studios bee logo that appears as the tab icon. The question is how do we enable GSFP to access the asset manifest in the first place when it's just a serverless cloud function hosted by Google?

The good news is that the asset manifest is actually accessible as a route through the website's domain name. You can view it for yourself by visiting `films.buzzstudios.org/asset-manifest.json` in a browser. Since this information can be retrieved with an HTTP request, all we need to do is give GSFP the ability to make its own HTTP requests.

The Python requests module lets us do exactly that. All we have to do is make a simple HTTP request to the above link, ingest the response as a JSON object, look up the keys for main.css and main.js, and we have the names of the files we need to allow React to work in our new static pages.

These values are then simply passed into the template library to be inserted into link and script tags, completing the dynamic linkage.

#### Important note

Please keep in mind that while this method allows the static pages to be generated with the proper build hashes *at the moment they are updated* (as triggered by a Firestore update), this does not mean that they will change when a new version of the website is deployed. This means all static pages will need to be regenerated every time a new version of the website is given the `firebase deploy` treatment. Luckily, we have added a very easy way to do this. Developers may benefit from encapsulating the deploy command and the below method into a single bash script in order to reduce the risk of forgetting to do this.

## force-static-refresh

This cloud function is used for a vital purposes—applying a general change made to the .html template or to the asset linkage to all of the currently-existing static files. It can be used to update existing files, regenerate any missing ones, and ensure that React is properly re-linked every time a new version of the website is deployed. The way it works is fairly simple:

```
# Initialize a connection to Firestore using the firebase_admin library

try:
    app = firebase_admin.initialize_app()
except:
    firebase_admin.delete_app(firebase_admin.get_app())
    app = firebase_admin.initialize_app()

# Create a reference to the films collection

db = firestore.client()
ref = db.collection("films")
docs = ref.stream()

# Generate a random number

rand = random.randint(0, 1000000)

# Update an unused field name in every film record with the same random number

for doc in docs:
    doc.reference.update({"force": rand})

# Complete with a message of success and an OK status code

return ("Done", 200)
```

This function simply makes a minimal change to every single film record by assigning a random number to a field that has no relevance to any public-facing information, which we call `force`. This triggers the Eventarc trigger for every single film record, causing a new static file to be uploaded for all films. These new files simply replace the old versions by the same name in the storage bucket, meaning that this function can be run at any time to ensure that all static pages are up to date with the latest form of the .html template and the JS/CSS build hashes.

Ask the archive supervisor for the URL that triggers this function in your browser.

## generate-sitemap

This section will discuss a vital cloud function that allows crawlers to find all the information they need to index our pages.

### What is a sitemap?

Sitemaps are a standardized format that allow all available distinct pages on a website to be listed and described. Since Google published a Sitemap standard for how these should look, web crawlers have been attuned to this most common form of sitemap, which has allowed for much more ease in search engine optimization. Sitemaps take the form of XML trees, which should be accessible via HTTP web request.

### How sitemaps are constructed

The Sitemap standard requires that the root XML element be named `urlset`, and each child of that root should have the name `url` (one for every page on the website). At a base level, each `url` node should have two children named `loc` (for the page's canonical URL) and `lastmod` (for the date the page was last modified). An additional feature allows us to link in other XML "namespaces" to expand the descriptive content of each `url` entry. Thus, using the `video` namespace, we also allow crawlers to read additional information specific to the videos that appear on each page. The following snippet reflects the first several entries of the current sitemap.

```
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:video="http://www.google.com/schemas/sitemap-video/1.1">
    <url>
        <loc>https://films.buzzstudios.org/abundance</loc>
        <lastmod>2025-05-28</lastmod>
    </url>
    <url>
        <loc>https://films.buzzstudios.org/alaicr</loc>
        <lastmod>2025-05-28</lastmod>
        <video:video>
            <video:thumbnail_loc>https://storage.googleapis.com/buzz-studios-7f814.appspot.com/alaicr-thumbnail-1688446710611.png</video:thumbnail_loc>
            <video:title>As Long As I Can Remember</video:title>
            <video:description>While celebrating his birthday, Eric realizes that how he feels about his best friend is different than he once thought.</video:description>
            <video:content_loc>https://films.buzzstudios.org/videos/alaicr</video:content_loc>
        </video:video>
    </url>
    <url>
        <loc>https://films.buzzstudios.org/aloneatnight</loc>
        <lastmod>2025-05-28</lastmod>
        <video:video>
            <video:thumbnail_loc>https://storage.googleapis.com/buzz-studios-7f814.appspot.com/aloneatnight-thumbnail-1688446576316.png</video:thumbnail_loc>
            <video:title>Alone at Night</video:title>
            <video:description>Grieving the loss of his best friend, Harry puts his trust into someone he really shouldn't.</video:description>
            <video:content_loc>https://films.buzzstudios.org/videos/aloneatnight</video:content_loc>
        </video:video>
    </url>
    <url>
        <loc>https://films.buzzstudios.org/alternativefuel</loc>
        <lastmod>2025-05-28</lastmod>
    </url>
    <url>
        <loc>https://films.buzzstudios.org/alternativemedicine</loc>
        <lastmod>2025-05-28</lastmod>
        <video:video>
            <video:thumbnail_loc>https://storage.googleapis.com/buzz-studios-7f814.appspot.com/alternativemedicine-thumbnail-1688845250952.png</video:thumbnail_loc>
            <video:title>Alternative Medicine</video:title>
            <video:description>A man worried about his health and future seeks advice from a doctor. However, he's in for a surprise when his doctor shares very unconventional wisdom.</video:description>
            <video:content_loc>https://films.buzzstudios.org/videos/alternativemedicine</video:content_loc>
        </video:video>
    </url>
</urlset>
```

A few key points stand out here:
- Each entry is clearly identified by a canonical URL, which should match the canonical `link` tag on the matching page's static html content.
- The lastmod field makes it more clear to crawlers which pages need to be re-indexed. Every film record has a `lastmod` field that gets updated when a user modifies it through the admin pages.
- Publicly-released films include a `<video>` tag that includes the thumbnail location, title, synopsis, and CDN-associated URL of the video file. This provides additional vital page context to crawlers.

The generate-sitemap cloud function, in a similar manner to GSFP, will retrieve all of the existing films, iterate through them, form a `<url>` tag tailored to the film's metadata, and insert it into the `<urlset>` node. The function will then upload this file as `sitemap.xml` to the same location where all of the static pages are stored.

### Scheduled refreshes

In order for the sitemap to reflect the proper content of each page, it must be periodically refreshed (similarly to the static film pages). Since this file only changes to reflect small film modifications that don't often happen and its refreshing is not as vital as refreshing the static pages, we've used the Cloud Scheduler service to run this cloud function every Monday at 9:00 AM, Eastern Standard Time. If for whatever reason the sitemap file is missing or needs to be updated immediately, just run the cloud function using its associated URL like force-static-refresh.

### Role in indexing

Sitemaps are essentially the authoritative word in what pages exist on a website. They are by far the easiest way for crawlers to discover individual pages, and thus the existence of an up-to-date sitemap is very important for proper SEO. There are a few ways the sitemap is made known to crawlers.

#### robots.txt

robots.txt is a standard file that all SEO-compliant websites contain in their root directories. It's a file that allows websites to point to desired resources for indexing as well as disallow interactions from bots if desired. Indexing or the lack thereof are what form the distinction between the regular web and the deep web.

The contents of the film archive's robots.txt file are very short. They read the following:

```
# https://www.robotstxt.org/robotstxt.html
User-agent: *
Disallow:
Sitemap: https://storage.googleapis.com/buzz-studios-7f814.appspot.com/static_pages/site_map.xml
```

All this file does is allow all types of user agent bots to crawl the website, prohibit nothing, and point to a permanent link to whatever the latest version of the sitemap is (considering that any updates to the sitemap will cause the file in the storage bucket to be replaced, and the link will not change).

#### Google Search Console

Google Search Console is also a very helpful tool for SEO discovery—once verification of a website is provided by adding a TXT record to the domain's DNS settings, one can submit direct links to sitemaps, request refreshes of outdated pages, and view statistics on what types of searches are driving traffic. This tool can also provide live simulations of page crawling, which can help to ensure that canonical URLs are properly identified, rich metadata such as Movie and VideoObject are detected, and more.

#### Indexing rules

The presence of a link in the sitemap will largely determine whether it gets indexed by Google or not. As of now, with pre-configured categories, the following rules have been implemented within the cloud functions themselves:

- All regular films are added to the sitemap and indexed.
- All self-guided films are added to the sitemap and indexed.
- Bonus films are not added to the sitemap and are not indexed.

Currently in-progress is a method to override category rules for individual films should there be a need to suppress a normally-indexed film from indexing and vice-versa.

# Implementation: Static page and sitemap hosting

The previous section covered the cloud functions that serve to generate static pages when films are created or modified and insert them into the storage bucket. It additionally covered the cloud functions that serve to construct a sitemap. This section will cover the cloud functions that are used to produce HTTP responses that allow the website to serve these generated .html and .xml files. Keep in mind that all cloud functions involve some form of HTTP response, but the generation-focused functions usually only return a small string of text and a 200 status code.

## serve-static-page

Firstly, we need to enable our web app to actually access the .html files that have been generated and serve them as though they were static files living in the web app's local files. We do this by creating a cloud function called serve-static-page, which lives on the `us-central1` server. This will be important later.

### Required libraries
- google-cloud-storage — For accessing the storage bucket.
- flask — For forming a rich web response.

### Implementation

Recall that film pages on the website are accessed via URLs resembling the following: `https://films.buzzstudios.org/filmid`. Thus, we need to use this film ID to identify the film that's been requested. Since this cloud function is triggered by way of an HTTP request, the request data (including the destination URL, which is just what the user typed into the browser) is made available to us.

```
def serve_static(request):
    filename = request.path.replace("/", "")

    client = storage.Client()
    bucket = client.get_bucket('buzz-studios-7f814.appspot.com')
    blob = bucket.blob(f"static_pages/{filename}.html")
```

This first section simply takes the request path, which is the text after the domain name (i.e. `/filmid`) and removes the slash, leaving just a film ID. Then, the function connects to Google Cloud Storage and searches for a .html file in the static_pages directory that has the name `filmid.html`.

```
status_code = 200

if not blob.exists():
    blob = bucket.blob("static_pages/404.html")
    status_code = 404
```

This part is where we verify that the film is actually real. Think of a blob as a file reference. We've linked this "blob" to the path where we expect our static page to live, so we can simply check if the file exists. Assuming our generation functions have worked correctly, the absence of a static page can only mean that the film doesn't exist in the first place. What we'll do in that scenario is change the file reference to the "404.html" static page, which is displayed when a resource cannot be found. (This page is both a static file and an actual film record called "404", as the website's 404 page is really just the regular watch page loading a joke film.) If this is the case, we change the status code we want to return to 404.

Note that in order to enable good web communication between our services, we should be following the HTTP standards for status codes as accurately as possible. Here are some common codes you have probably seen before:

```
200 - OK
400 - Bad Request (e.g. missing inputs)
401 - Unauthorized (the user has not logged in)
403 - Forbidden (the user has logged in but lacks permissions)
404 - Not Found (the resource being requested doesn't exist)
418 - I'm a teapot (used when a teapot is asked to brew coffee, this is a real status code by the way)
500 - Internal Server Error
```

The most well-designed cloud functions will have strong exception handling to avoid 500s.

Anyway, the next step is to retrieve the content of the page we'd like to serve, whether it's the film's static page or the 404 page. We downloads its content as plain text.

```
html = blob.download_as_text()
response = make_response(html, status_code)
response.headers["Content-Type"] = "text/html"
response.headers["Cache-Control"] = "no-cache, no-store, must-revalidate"
response.headers["Pragma"] = "no-cache"
response.headers["Expires"] = "0"
```

We then form an HTTP response using the HTML text and the appropriate status code, whether it's 200 for a proper film link or 404 for a nonexistent film. (Making sure to use the right status code also ensures that crawlers know what they're looking at when they access a page that doesn't exist anymore or never existed in the first place.)

Before sending back the HTTP response, we include a few response headers that will be important. Mainly, by setting the Content-Type header to text/html, we make it clear to the client that the content coming back is in the form of an HTML file that should be loaded for the user. We've also temporarily blocked these static pages from being cached to prevent outdated information persisting on client or server machines for longer than desired.

Finally, we return this response, and whatever entity called the function will be provided with a standard HTTP response containing a webpage, which is exactly how web apps normally serve their content in the first place.

```
return response
```

### serve-sitemap

This function does largely the same thing as serve-static-page, but on a much more limited scale—its only job is to send back the sitemap, which is just a single file that is always in the same location. This makes this function's work quite easy.

```
client = storage.Client()
bucket = client.get_bucket('buzz-studios-7f814.appspot.com')
blob = bucket.blob(f"static_pages/site_map.xml")

if not blob.exists():
    return make_response("Not Found", 404)

html = blob.download_as_text()
response = make_response(html)
response.headers["Content-Type"] = "application/xml"

return response
```

All we need to do is connect to the storage bucket, request the previously-known sitemap file path, download its text, and send it back in an HTTP response with content type application/xml. While XML is very similar to HTML structurally, it serves a different purpose, and thus loading this HTTP response in a browser will provide an XML-specific text viewing experience rather than trying to render a visual webpage.

### request-film-seo

This cloud function is used to create permanent URLs for publicly-released films that, rather than accessing the storage bucket directly, still require usage of the content delivery network (CDN). The purpose of these permanent URLs is to give crawlers the ability to index videos and video pages by verifying the existence of these public films while avoiding exposing these direct storage bucket links to the public. This is important because individual streams of videos from the storage bucket run up costs significantly quicker than using the cache-based CDN. In fact, prior to the rollout of the CDN, streaming individual films would cost a flat rate per view.

This function is extremely similar to the regular request-film function that has existed for a long time, with a key difference that instead of returning a signed CDN link as part of its response content, it forces a redirect to a signed CDN link directly. This essentially means that while the same URLs will lead to the same public films, the actual URLs that are used to request them will be different every time.

As we'll discuss later, we've configured this function to provide HTTP responses for URLs resembling `https://films.buzzstudios.org/videos/filmid`. Thus, the first step is to isolate the film ID.

```
film_id = request.path.replace("/videos/", "")
```

Then, we just need to connect to Firestore and retrieve the film's metadata. If the film is restricted or unavailable, it is not appropriate to serve the video file in this manner (only publicly-released videos are exposed for indexing). In that case, we return a basic 401 (Unauthorized) response instead, since this function provides no opportunity for access code authentication in the first place.

After that, just in the same manner as request-film, a signed CDN URL for the film file is formed with a time-to-live of one week. This differs from the usual links that are provided for the video player, which only last one hour. This longer time is intended to give crawlers time to access the video using the same redirected URL before it becomes invalid.

After generating the URL, the finishing touch is to return it as an HTTP response. However, instead of a traditional response, it gets served as a redirect with code 307, for Temporary Redirect (this indicates that the URL used to access the video is still the "true" URL of the resource).

```
return redirect(url, code=307)
```

Thus, when a URL like this is loaded in the browser, it will simply change to a familiar-looking signed URL from `cdn.buzzstudios.org`.

# Implementation: Putting it all together

So now we've gone over several cloud functions, and they serve each of the following purposes:
- Generating static pages for each film
- Forming a sitemap listing the canonical URLs of every film
- Serving static page content as an HTML document response
- Serving sitemap content as an XML document response

The last step in enabling SEO on the film archive is linking these cloud functions to the web app itself.

As far as the static page generation and the sitemap generation, our work is largely done for us. Static pages are created automatically when appropriate and the sitemap is refreshed at least once per week. The remaining work surrounds linking the functions that serve this content with the web app.

## firebase.json

firebase.json is a file that defines URL routes and their intended results for our web app. It's important to distinguish these routes from those that appear in React Router. Recall that React Router operates like this:

```
const App = () => {
  return (
    <>
        <BrowserRouter>
          <Routes>
            <Route path="/" element={<HomePage />}/>
            <Route path="/:id" element={<WatchPage />}/>
            <Route path="/admin" element={<AdminLogin />}/>
            <Route path="/myfilms" element={<AdminPage />}/>
          </Routes>
        </BrowserRouter>
    </>
  )
};

export default App;
```

It's important to keep in mind that React Router's work is entirely concerned with re-rendering page components to give the *appearance* of a new page. However, new HTTP requests are not made when React Router routes are accessed, and thus this gives rise to the single-page application model.

firebase.json is where the actual static routing process comes into play. This file defines what should happen when different URL routes are accessed. Prior to the implementation of SEO practices for the film archive, the file looked like this:

```
{
  "hosting": {
    "public": "build",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [ 
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
}
```

The `rewrites` key is the most important one here. By using the wildcard operator `**`, this rule essentially stated that no matter what the URL path, all requests should serve `index.html`. Of course, `index.html` is configured to load React, and upon loading, React Router looks at the URL after the fact and renders out components accordingly. We're going to make the URL rewrite behavior a bit more complex—now, we in fact have dozens upon dozens of pages that we want to be loaded statically. It's no longer an option to only serve `index.html`—we've now generated all of these static pages that are linked in the sitemap, and we just need our web app to know where to find all those pages. It wouldn't be practical to store them all locally in the web app, but luckily, Firebase allows us to do a very useful thing.

```
{
    "source": "/**",
    "run": {
        "region": "us-central1",
        "serviceId": "serve-static-page"
    }
}
```

By adding this routing rule above the wildcard rule, we tell our web app that we would like any request that contains a path suffix to be routed differently. This is indicated by the / character, plus the wildcard operator `**`. However, instead of just pointing Firebase to an html file it can find locally, we ask it to run `serve-static-page` instead. What will then happen is the web app will make an HTTP request to serve-static-page, which will return an HTTP response containing the specific static page content we're looking for—essentially, instead of sending an HTTP response containing the local file `index.html`, we're replacing it with the cloud function's HTTP response containing the static page content. 

This means that all that pre-generated site content created by GSFP is sent to the client just as `index.html` would! React then loads in, React Router takes a look at the URL, and the appropriate page is rendered into the page. That last step happens in the blink of an eye, not to mention that the static page is already designed to resemble the end result that React will produce.

However, there a few last considerations to put into place.

```
{
    "source": "/**.xml",
    "run": {
        "region": "us-central1",
        "serviceId": "serve-sitemap"
    }
}
```

We need to make sure that the sitemap can be accessed through the `films.buzzstudios.org` domain name, as tools like Google Search Console require this. For the sake of simplicity, we've specified that any path suffix ending in .xml will route to serve-sitemap's HTTP response. Perhaps a bit more broad than necessary, but it works.

The last step is to reserve the routes /admin and /myfilms. These pages are not to be indexed and require no specially-tailored static page content. It just fine to treat them in the single-page manner and load them into the empty `index.html` file. (In fact, this is the best way to do it, as they should not have canonical URLs or be included in the sitemap.)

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

We just connect these to `index.html`. React Router will do its thing and check the URL suffix and load in the appropriate components. As far as the browser is concerned, these two routes are the same page.

Note that Firebase rewrite rules need to be in order of priority—that is, the first matching rule will be used. Therefore, they'll need to be ordered from most specific to most general, with the above two routes coming first and the basic wildcard route coming last.

Also, a useful thing to know is that you can make hosting changes and deploy them without having to rebuild the project and change the build hashes by running ``firebase deploy --only hosting``.

# Conclusion

So what has all of this achieved?

- We've given films the ability to be recognized as individual entities within the archive.
- We've given films the ability to be searched on Google and other search engines, allowing for more recognition and publicity.
- We've enabled rich results on social media when sharing film links.
- We've provided the necessary automations and best practices needed to apply these optimizations to all future films.

There's always more work to be done! It never hurts to keep researching best SEO practices, making optimizations to the generated pages, keeping an eye on server costs and ways to reduce them, and documenting any future changes that are made.