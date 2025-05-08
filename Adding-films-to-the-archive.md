It will be the job of the curators on the archive team to keep the website's catalog updated continuously. This page will detail how this is done, as well as some recommended best practices.

## Getting an account on the archive
To be able to add or modify films on the website, you'll need to be given an account by the archive supervisor or by a member of the Exec Team. Keep in mind that archive accounts are passwordless—to log in, all you need to do is enter your email address, and a one-time link will be sent to it. If your email has been approved for curator-level access, you will be able to view the film detail edit page.

You may choose to use your personal or GT email address, whichever you prefer.

## Logging into the archive
In order to log into the archive's film information system, you'll need to visit `films.buzzstudios.org/admin`.

![image](https://github.com/user-attachments/assets/4b4eaf1b-3e3a-4d2f-893c-b8b6266934ee)

From here, just type in your email address and click the button. You should then receive an email with a subject line resembling the following: 
```
Sign in to Buzz Studios Film Archive requested at 2025 May 08 18:06 UTC
```

From there, just click on the hyperlink in the email that reads `Sign in to Buzz Studios Film Archive`.

## The admin page

The first menu you'll see will give you the ability to create a new film or the modify/delete an existing one. Do note that deleting a film this way does not truly remove it from the database—it only suppresses it from the homepage.

When you're adding a new film, you'll need to choose a one-word ID. This will be the ID that identifies the film in the database, as well as what is used as the URL suffix for the film. For short film titles, the full title can often suffice.

**Example:** `films.buzzstudios.org/lunallena`

For longer films, you may consider acronyms/initialisms, or removing unnecessary words.

**Example:** "A Man in a Park on a Thursday Afternoon" becomes "maninapark"
**Example:** "The Rules of Improv" becomes "rulesofimprov"
**Example:** "For The Man Who Has One More Thing" becomes "ftmwhomt"

Keep in mind that directors will be sharing these URLs for their marketing and portfolio purposes, so make sure it isn't too daunting or overwhelming.

When you click on the dropdown menu that reads "Existing Films," you'll be given the choice of every film that appears on the archive. It includes all categories of films (regular, self-guided, and bonus) in one list, so you may have to scroll through to find what you're looking for. Fortunately, it is alphabetical.

![image](https://github.com/user-attachments/assets/52fb7741-0e51-43cf-b86c-4b347a3290ee)

### Initial film details
![image](https://github.com/user-attachments/assets/6ea2dfb9-7c3d-455d-a614-0c1d48f5e9bc)

The initial film details page is where you'll enter the most important information about the film. Most of it is pretty self-explanatory, save for a few notes.

The "Semester Produced" field will accept values of any year from 2001 or later, prefixed by either Spring, Summer, or Fall. There shouldn't be any need to enter values that don't match this pattern.

Make sure that the director's name is formatted exactly the same as it is for their other films if they're a returner. There's no dedicated record for directors like there are for actors, which means their names must match exactly for their other films to appear on their watch pages. There should be no mispellings, preferred conventions (such as eliminating last names or including a middle initial) should be followed, and name changes should be applied to every film made by a specific person.

The "stars" field is not linked to the cast editor you'll find a few steps down in the process. It'll be up to your discretion how many actors should receive high-enough billing to be mentioned there. The average film will have three obvious choices for who should be listed as "stars," while others may have two or even one. Ensemble casts are trickier, but for those you can usually just mention the protagonist and leave the rest for the full cast list later.

The ideal synopsis is about three to five sentences. They shouldn't spoil anything, but they should give slightly more detail than a logline. Usually, directors will provide these themselves—if they're too long or too short, make the necessary revisions or ask for a new one.

All films should be added to IMDb, so make sure their appropriate links end up included in the metadata. Usually, the listing of a film on the archive is used as the supporting evidence for a film to be added to IMDb in the first place, so in pretty much all cases you'll need to go back and add the link later.

As of now, three categories of films exist—regular, self-guided, and bonus. There's an ongoing effort to make these categories configurable, so they may change in the future as new film designations arise.

The access field allows you to choose whether a film will be publicly accessible, subject to an access code, or unavailable. This field also presents the options of "Pre-Production," "Production," and "Post-Production," all three of which have the same effect as "Unavailable" but add a label to the thumbnail to indicate its completion status.

Keep in mind that if you update details for an access-restricted film, you'll need to type the access code in again, even if you don't intend to change it. This is a consequence of the fact that access codes are not stored in plaintext in the database, though this should probably be fixed to leave the code unchanged if that field is left empty. The access code field will only appear if access restriction is selected.

### Uploading a video file
![image](https://github.com/user-attachments/assets/7ca99308-5641-420b-81bc-c7ace086ea47)

When first adding a film, this menu will allow you to upload the file. If the film hasn't been produced yet, you can choose "Make Unavailable" to skip this step. This will override your previous access setting. If you're modifying an existing film, an additional button reading "Keep Current File" will allow you to leave the video file unchanged.


