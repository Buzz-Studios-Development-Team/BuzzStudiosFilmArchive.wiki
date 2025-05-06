The Buzz Studios Film Archive website comprises the vast majority of the software work involved with this project. It was originally created using create-react-app, which generates a minimal ReactJS project.

# React
React is a web framework that is used to create reusable components, which essentially encapsulate HTML/CSS/JavaScript snippets into reusable tags (much like object-oriented programming). These are extremely useful for websites such as the film archive, where a single element of the page may need to be dynamically repeated a number of times with different input parameters (for example, the tiles that appear on the film selection page).

Being a JavaScript library, packages are managed through the Node Package Manager, or npm. This will be one of the command-line interfaces necessary to have in order to be able to build and run the project locally. The other is the Google Firebase CLI, which will be described later.

### Page structure and routing
You may notice that the file structure of the website project does not contain any `.html` files. This is because React projects are entirely encapsulated in a component structure. The file named `App.js` simply serves to ascertain the user's intended destination and render only the components relevant to that destination. This is accomplished using the `react-router-dom` package.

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

This code snippet defines a very simple component, which is defined in a dedicated file `App.js`. Components can be class-based or function-based, though the vast majority of existing components in the project are function-based. All this means is that the component will "return" a snippet of HTML that can be dynamically updated according to state, which is very important in other components in the project. This component simply uses the BrowserRouter component to define four possible routes.

1. When the user accesses the website with no page routing information (that is, simply `films.buzzstudios.org`), the App component will render the HomePage component, which defines the entire contents of the film selection page.

2. When the user accesses `films.buzzstudios.org/admin`, the AdminLogin component will be rendered. This page simply prompts the user for an email address to send a one-time login link to.

3. When the user access `films.buzzstudios.org/myfilms`, the AdminPage component will be rendered. This page is the GUI that allows curators and officers to modify information on the website and add new films. It will only work when authenticated, which must be done using a link received from the AdminLogin page.

4. Any other URL suffix will be assumed to be referring to a film listing. The colon operator indicates that the suffix is to be treated as a variable. When the WatchPage component is rendered, it is able to access the contents of the `id` variable in order to determine which film to display. If the film does not exist, a joke "404" film will be loaded instead.

### Component hierarchy
The most well-organized React projects take full advantage of the modularity of components. At the end of the day, a React project is simply the sum of a great many components that make up even bigger components. Treating the project with this in mind, considering any element that may appear multiple times (or even simply represent a well-defined purpose) should be made its own component, will maximize maintainability.

Here is a breakdown of some of the components that currently exist as an example of this. Keep in mind that components almost always contain other components, and components can also have information passed into them dynamically in the form of props.

```
<HomePage>
--> <BuzzHeader>
--> <IntroStatement>
--> <FilterTools>
--> <Film>

<WatchPage> (this one needs work)
--> <BuzzHeader>
--> <Film>

<AdminPage>
--> <BuzzHeader>
--> <ErrorDialog>
--> <AdminControls>
   --> <ManageActors>
   --> <UserManager>
   --> <InitDetailsTab>
   --> <VideoUploadTab>
   --> <ThumbnailUploadTab>
   --> etc.
```

# Firebase
Google Firebase is a subunit of Google Cloud, which is the cloud computing service provided by Google. For those unfamiliar with cloud computing, it is essentially the result of a long process in which software enterprises have pivoted from hosting and maintaining their own servers to renting space on massive server farms hosted by some of the largest companies in the world. There are pros and cons to this—such a thing is in most cases much cheaper than the overhead of hiring dedicated IT/server professionals to maintain in-house systems. Much of the infrastructure necessary to host this website is already offered by Google and Amazon for a variable monthly fee, and thus it provides a significant amount of convenience for a project maintained by busy college students. Minor benefits include the certification necessary for secure HTTPS communication, as well as basic guarantees of security.

You can read more about the Firebase services used by the Film Archive on the dedicated page.

### How Firebase is integrated into the codebase
The Firebase CLI (command-line interface) allows for existing web projects to be associated with Firebase projects created in the online interface (associated with individual Google accounts) and synchronized, much like GitHub. Once new changes to the website are tested and approved, they can be pushed to the production website using the following commands:

```
npm run build
firebase deploy
```