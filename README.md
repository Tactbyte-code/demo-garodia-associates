# Garodia & Associates website (redesign)

Plain HTML, CSS and a small script. No build step, no external libraries, no CDN.

## Preview
    cd site
    python -m http.server 8000
Open http://localhost:8000/

## Folder
- site/             upload the CONTENTS of this folder to the web root
- site/index.html   homepage (index.htm redirects to it)
- site/assets/      CSS, JS, images, fonts (font licences included)
- site/VAT/, site/Local Resources/   old documents at their old paths
- PROGRESS.txt      every change and every open client question

## Deployment (only after client approval)
1. Take a full backup of the current hosting.
2. Upload the contents of site/ over the web root. Keep the folder names as they are (they contain spaces).
3. Make sure the server serves index.html before the old index.htm.
4. Check the homepage, one PDF from each resource page and the phone, email and WhatsApp links on a real phone.
Old files not replaced by this upload (guestbook, Flash) stay on the server until someone removes them.
