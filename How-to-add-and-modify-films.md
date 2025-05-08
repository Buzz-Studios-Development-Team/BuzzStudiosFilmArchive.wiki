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

**Example:** "A Man in a Park on a Thursday Afternoon" becomes "maninapark"\
**Example:** "The Rules of Improv" becomes "rulesofimprov"\
**Example:** "For The Man Who Has One More Thing" becomes "ftmwhomt"

Keep in mind that directors will be sharing these URLs for their marketing and portfolio purposes, so make sure it isn't too daunting or overwhelming.

When you click on the dropdown menu that reads "Existing Films," you'll be given the choice of every film that appears on the archive. It includes all categories of films (regular, self-guided, and bonus) in one list, so you may have to scroll through to find what you're looking for. Fortunately, it is alphabetical.

![image](https://github.com/user-attachments/assets/52fb7741-0e51-43cf-b86c-4b347a3290ee)

### Initial film details
![image](https://github.com/user-attachments/assets/6ea2dfb9-7c3d-455d-a614-0c1d48f5e9bc)

The initial film details page is where you'll enter the most important information about the film. Most of it is pretty self-explanatory, save for a few notes.

The "Semester Produced" field will accept values of any year from 2001 or later, prefixed by either Spring, Summer, or Fall. There shouldn't be any need to enter values that don't match this pattern.

Make sure that the director's name is formatted exactly the same as it is for their other films if they're a returner. There's no dedicated record for directors like there are for actors, which means their names must match exactly for their other films to appear on their watch pages. There should be no misspellings, preferred conventions (such as eliminating last names or including a middle initial) should be followed, and name changes should be applied to every film made by a specific person.

The "stars" field is not linked to the cast editor you'll find a few steps down in the process. It'll be up to your discretion how many actors should receive high-enough billing to be mentioned there. The average film will have three obvious choices for who should be listed as "stars," while others may have two or even one. Ensemble casts are trickier, but for those you can usually just mention the protagonist and leave the rest for the full cast list later.

The ideal synopsis is about three to five sentences. They shouldn't spoil anything, but they should give slightly more detail than a logline. Usually, directors will provide these themselves—if they're too long or too short, make the necessary revisions or ask for a new one.

All films should be added to IMDb, so make sure their appropriate links end up included in the metadata. Usually, the listing of a film on the archive is used as the supporting evidence for a film to be added to IMDb in the first place, so in pretty much all cases you'll need to go back and add the link later.

As of now, three categories of films exist—regular, self-guided, and bonus. There's an ongoing effort to make these categories configurable, so they may change in the future as new film designations arise.

The access field allows you to choose whether a film will be publicly accessible, subject to an access code, or unavailable. This field also presents the options of "Pre-Production," "Production," and "Post-Production," all three of which have the same effect as "Unavailable" but add a label to the thumbnail to indicate its completion status.

Keep in mind that if you update details for an access-restricted film, you'll need to type the access code in again, even if you don't intend to change it. This is a consequence of the fact that access codes are not stored in plaintext in the database, though this should probably be fixed to leave the code unchanged if that field is left empty. The access code field will only appear if access restriction is selected.

### Uploading a video file
![image](https://github.com/user-attachments/assets/7ca99308-5641-420b-81bc-c7ace086ea47)

When first adding a film, this menu will allow you to upload the file. If the film hasn't been produced yet, you can choose "Make Unavailable" to skip this step. This will override your previous access setting. If you're modifying an existing film, an additional button reading "Keep Current File" will allow you to leave the video file unchanged.

The file upload dialog will only accept .mp4 files. Since Blackmagic footage is delivered in .mov format, half of delivered Buzz Studios projects will remain in .mov format (albeit in a much friendlier codec than ProRes). Since everybody uses different rendering settings, best practice is to standardize the video codec and bitrate before uploading to the website. 

Bitrate refers to the compression level of the video. Straight out of the camera, the bitrate is extremely high, preserving as much detail as possible. ProRes is a lossless video codec developed by Apple, and .mov is Apple's QuickTime video file format. H.264 is the video codec commonly used for smaller-scale, compressed videos, and is much more friendly for playback on computers and web browsers. What you will likely see when a director sends in a copy of a film are the following:

* .mp4 format, H.264 codec, and a high bitrate
* .mov format, H.264 codec, and a high bitrate

High-bitrate files may exceed 10 GB in size.

We do not intend to sacrifice video resolution for playback ability—especially considering the preservation element of this website, films should be kept in their native resolution. Adjusting the bitrate, and thus the compression, will decide whether the file will play back smoothly over a web connection. We've found that a bitrate of 22 Mbps accomplishes this for 4K footage. This stands for megabits per second, and the lower this value is, the smaller the file will be, and the more compression will be evident.

Keep in mind that overly-compressing a video will sacrifice much of its fine detail and eventually introduce very obvious artifacts. We should be striking a careful balance between playback smoothness and quality preservation. This is why downloading YouTube uploads of a film should only be done if it cannot be found anywhere else—YouTube videos have compression baked in and will not reflect the true quality of the video.

Once a video is received, it should be imported into the software of the curator's choice to ensure it matches the following:
* .mp4 format, H.264 codec, and a bitrate of 22 Mbps

You can expect such a file to be about 500 megabytes to three gigabytes, depending on the length. A few options for software to complete this conversion in include the following:
* Adobe Media Encoder, which is only available with an Adobe subscription
* DaVinci Resolve's "Deliver" tab
* Handbrake
* ffmpeg (a command-line tool)

Use whatever is most convenient for you to generate the web-friendly version of the film. You can then upload it to the website using this menu.

### Thumbnail upload page
![image](https://github.com/user-attachments/assets/f039caa9-838d-4e49-8270-fec36fe1ad7e)

Pretty straightforward here—just go ahead and choose a .png file that will serve as the thumbnail. The best thumbnails are aesthetically pleasing and highlight some key element of the film, whether it's an important character, an important location, an important vibe, or whatever else. Directors may or may not have preferences as to which scenes or shots their thumbnails should come from.

If the film has not yet been produced, choose the club logo file instead.

### Script upload page
![image](https://github.com/user-attachments/assets/a302d767-de48-4235-b0f2-0d561e40de0d)

We highly recommend uploading scripts to each film in order to preserve them. People are often curious to read the scripts of prior films, and they are useful teaching tools for future new members to get their feet wet with screenwriting and compare written scripts to their filmed final products. This file upload will expect a .pdf file. If the film is access-restricted, the script will also be subjected to the access code. Clicking the "Download Script" button will simply open a new tab with the CDN-authenticated link to the script. The Exec Team should set guidelines as to how directors may go about opting out of including their scripts, but it's best to assume they should all be included.

Click "Do not include script" if the video you're uploading doesn't have one (such as a demo reel or other bonus material) or if there's any reason not to upload it immediately.

### Caption upload page
![image](https://github.com/user-attachments/assets/ec5b1b61-946d-4d2f-b21b-735e071e1ea1)

The caption upload menu has a little bit more to it. We'll have a different section dedicated to how captioning on the archive works. For now, assume you have a completed English caption track for a film—this will take the form of a WebVTT, or .vtt file. These files are just plain text.

We've created a cloud endpoint that allows you to request AI-generated translations of your caption files using this menu. It's a little clunky at the moment—you need to upload a caption track and then return to this menu to make translation requests. You'll go ahead and choose a language and click Generate. The process of creating a translation will take about a minute or two, and an indicator should tell you that the file has been successfully created and deposited straight into the storage bucket. The video player will automatically load any non-English captions that have been created.

Right now, we're looking to polish up the AI prompting that produces these translations, so don't rely on it too heavily yet. There is also currently no way to manually upload non-English caption files, but this will depend on whether any speakers of such languages in the club are interested in creating caption tracks. I highly encourage seeking those people out—they'll do a much better job of capturing the spirit of the dialogue in other languages than AI is likely to do. For now, though, AI does a fine job.

Once you've generated translations, choose "Keep Current File." Otherwise, the generated translations won't be associated anymore and they will not appear.

### Cast list creation menu
![image](https://github.com/user-attachments/assets/ff9d571f-cc5c-44c7-90e9-9cc9de8e6a9e)

This menu is where you will create a full, comprehensive cast list. Of course, when you're uploading an as-of-yet-unproduced film, there will not be a cast list to add. Once the film has been completed and the director has written out the full credits, you should go back and add the cast list exactly as it appears in the credit sequence—keeping order and character names exactly the same.

Please keep in mind that these cast lists make use of the collection of actor names stored in the database, and therefore you'll be *associating* existing actors with their roles rather than simply typing in their names. What you'll need to do before you carry this out is log into the main admin page and take a look at the "Manage Actors" section.

![image](https://github.com/user-attachments/assets/25c4131b-01a4-44ce-b9d0-388b6c7bbbf8)

In this menu, you'll go ahead and add any newcomer actors to the list. Keep in mind that assuming all films have been properly documented, any returning actors will already exist in this list. You should double-check to make sure nobody is added twice, since the point of this menu is to create a list of individual actors that can be mapped to multiple films. For any non-existing actors, add their preferred name (check their talent release for this), IMDb link if existing, and personal website if you can find one. (The ability to actually view these links has not been implemented yet.)

If you need to edit any details or remove an actor (only do that if you've made a mistake), find their name in the dropdown and click the appropriate button.

Once all the actors you intend to include have been added, go back to the cast list creation menu and click "Create Cast List."
![image](https://github.com/user-attachments/assets/cc3b1329-ad75-4a61-98d0-a0be1dc0771a)

You can then go ahead and begin picking actors from the dropdown and adding their associated role. Keep in mind that you should be adding actors in order of their billing in the credits, so if any are out of order, you'll need to delete the ones below them and add them again. Once you're done, click finish.

### Confirmation menu
You'll now be shown a summary of the primary information you've provided for the film. If it all looks right, click "Submit Changes." A confirmation menu will appear to tell you that your changes have been published to the archive.

## Other tools on the admin page

### Managing film order
![image](https://github.com/user-attachments/assets/faa8b4ef-203e-4411-9d14-b6ca896f749a)

Films within a semester should be in order of their production. If any are out of order, you'll need to use this menu to rectify that.

You'll see that when you choose a semester, all categories of films from that semester will appear. Simply click "Add" starting with the first film produced that semester and ending with the final one—much like the cast list, use the "Remove" button if you make a mistake.

It's up to you how to handle the different categories—as long as the films are all in order relative to one another, it doesn't matter whether you choose to order each category separately or interleave them together (for example, adding all regular films first, and then adding self-guided films versus ordering everything exactly as produced).

### Managing users
Admins and execs will see a menu allowing them to grant access to email addresses of their choice. Their ability to do this is decided by role—admins can create execs and curators, while execs can only create curators, and curators cannot see this menu.

## Some recommended practices
Here are some practices I recommend as a film archive curator.

1. **Stay on top of directors.** Directors are required to always send the latest versions of their films to the archive team. In the vein of Rule 34, if the film exists, it should be on this website. Films should be sent to you over a file sharing platform like OneDrive, and not a video sharing platform like YouTube or Vimeo. These websites introduce compression that we aren't looking for. If any information is missing from a film that you can't find yourself, such as a synopsis, make sure to get one from the person responsible.

2. **Add films as soon as they're chosen.** There's a symbolic tradition of adding a film to the archive as soon as it gets selected for production, allowing members to view everything that's coming up as well. (Those films have the "Pre-Production" label and use the bee as a thumbnail.)

3. **Update the films once they've wrapped shooting.** Once a film has wrapped, you should change its status to Post-Production and pull a nice thumbnail from the raw footage. Since the president usually handles raw file sharing, you should work with them to get this file. Add a very basic color grade and upload it as soon as possible.

4. **Be aware of the access restriction factors for each film.** Films typically begin as access-restricted when actor copies become available, as these are rarely considered to be the final version. The goal is to keep films access-restricted only as long as they need to be. Article XIII of the club constitution discusses this matter. The general rule is that the film may stay access-restricted as long as it has not been finalized yet or it's subject to festival embargoes. If there are no festival embargoes in place and the film has gone over a year without being superseded, Buzz Studios is entitled to release it publicly. This ensures that all films eventually end up viewable, as this is the ultimate goal for every entry on the website.


