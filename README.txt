KOYAME WEBSITE - HANDOVER NOTES

WHAT IS HERE
index.html   The complete website: page, styles, scripts and logo in one file.
photos/      Empty. Put the team photos here.

TO PUT IT ONLINE
Upload index.html and the photos folder to any web hosting. There is no build
step, database or server code.

TO EDIT
Open index.html in a text editor and search for "EDIT HERE".
- COMPANY: email, phone, address and hours. The WhatsApp buttons use the same
  phone number.
- PEOPLE: name, service and photo, for example
  { name: "Full Name", service: "IT services", photo: "photos/name.jpg" }
  Square photos of about 800 x 800 pixels work best.
  A person appears only once their name is filled in. Until then the whole
  "Our people" section and its menu links are hidden.
Other text is ordinary HTML in the same file.

STILL TO DO BEFORE LAUNCH
1. Add the four people's names and photos.
2. Have Koyame confirm the service descriptions, "How we work" (including
   the "What you get" lines), vision, mission
   and values. Much of this wording is a draft.
3. Enquiry form: it opens WhatsApp (or the visitor's email app) with the message
   written. The visitor presses send there. The page itself does not send or
   store anything. Connect a form service or server endpoint if enquiries should
   also be saved (search for "#form").
4. Test on real phones. It has been checked at phone and desktop screen sizes
   in a desktop browser only.

GOOD TO KNOW
- The site links to these existing pages, which must stay online:
  https://www.koyame.in/jobs
  https://www.koyame.in/privacy
  https://www.koyame.in/terms
  If this replaces the koyame.in homepage, keep the existing login page
  (/admin) too. This site does not link to it.
- The KhataChat section links to https://khatachat.com/
- The font (IBM Plex Sans) loads from Google Fonts. Without a connection a
  standard system font is used.
- Speed of the industries street: change STREET_PACE in index.html. A higher
  number is slower.
- The scroll animation is plain JavaScript on a canvas, with no libraries. It
  is switched off for visitors who have "reduce motion" turned on.
