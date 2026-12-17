# Birthday Surprise 💖

A pink, interactive birthday card. Pure HTML + CSS + JavaScript - no Python,
no server, no installs.

## Open it on your computer
Double-click `index.html`.

## Change the texts and photos
1. Open `js/config.js` in Notepad (or any text editor).
2. Change the names, letter, diary, bubble messages and gift message. Save.
3. Put your own photos in the `img` folder and set their names in `config.js`
   (e.g. `src: "img/us.jpg"`).

## Put it online and send a link (GitHub Pages)
1. Create a free account at github.com -> New repository (Public).
2. Add file -> Upload files -> drag EVERYTHING in this folder
   (index.html, css, js, img) -> Commit changes.
3. Settings -> Pages -> Deploy from a branch -> main / (root) -> Save.
4. After 1-2 minutes your link appears:
   https://YOURNAME.github.io/REPO-NAME/

(Netlify Drop - app.netlify.com/drop - also works: just drag this folder.)

## Scenes
Envelope -> Secret Diary -> Our Memories -> Cut the Cake -> Make a Wish ->
Floating Wishes -> Gift Box.

Note: the wish is only shown on screen; it is not stored anywhere.
Fonts load from Google Fonts (internet needed for the exact look).


## Photo carousel ("Memories with U")
The photos slide like a 3D coverflow: tap the arrows, swipe/drag, tap a side photo or use the keyboard arrows.
It auto-slides until the visitor touches it. Add or remove photos in `js/config.js` (any number works; 5+ looks best).
Best photo size: portrait 3:4, e.g. 600 x 800 px, under 300 KB each. Photos are cropped from the centre to fill the card.
