TECH LAB VIRTUAL PHONE 1.0
==========================

Extract the entire ZIP. Open index.html in a current browser, then choose Open phone.
If your browser limits local file storage, open a terminal in this folder, run
python3 -m http.server 8000, and open http://localhost:8000/.

The phone works without a Tech Lab session. Inbox, camera, calendar, tasks and
other account screens show sample data. The notepad, appearance preferences and
installed apps are stored by your browser, not uploaded. Nothing connects to
Tech Lab admin, Gmail, a real calendar or a real camera.

TRY AN APP
Open Phone > Install App > Try a sample ZIP > Install app > Open Field Guide.
Or choose the included phone-app-starter.zip file yourself. Install App also
lets you remove it or replace it with a package that uses the same ID.

ZIP FORMAT (VERSION 1)
Root-level app.json, up to six small HTML pages, and optional local CSS.
app.json declares format "tech-lab-phone-app", version 1, a lowercase ID,
a name, an optional short text icon, a pages array of title/file entries,
and an optional style filename. Use the sample ZIP as a template.
This version does not install APKs or execute imported scripts.

Phone navigation: Back, Minimize (then Resume), Close, and a separate Home button.
Drag down or tap the top handle for Quick settings. Tap the small house icon
or swipe up on it to open the drawer. It shows nine apps a page. Tap arrows
or swipe left/right to move between pages. Use Edit apps to reorder icons.
Install App stays last. For shortcuts, use Edit Home, open the drawer, then
drag an icon onto Home. Unpinning does not uninstall apps. Both layouts are
stored in the current browser. Settings contains working display and chime
controls, app management, a schematic Tech Lab map, and phone information.
The demo map shows a fictional location; it never uses device GPS.
Music plays your local files or the included demo sound. Open Pandora opens
its official site in a separate tab; no account linking is built in.
Mix app shortcuts and widgets across Home pages. In Edit Home, drag a widget
by its grip to move it or the corner to resize it. It can be half or full width,
and compact or tall. Tap a folder to open it over Home without scrolling.
The built-in Phone keypad cannot place a call. Clock shows device-local time.
Files imports only your selected files and stores them in this browser.
Browser opens most public HTTPS addresses and searches in separate tabs.
The standalone Calendar and agenda widgets have sample entries; no Google
account or Tech Lab data is included. The optional PIN starts unset and is a
screen lock only, not encryption or a replacement for account security.
The displayed battery is
virtual; connection status is the browser's own online/offline indicator.
