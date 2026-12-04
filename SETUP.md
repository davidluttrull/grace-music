# Music Schedule: Setup

Volunteers open a web page on their phones, type their name, and see the dates they're serving. They can also browse every upcoming service, with the songs, accompanists, Congregational Singers, and media team.

It has two parts:

- **The script** (`Code.gs`). It lives inside the **Music Schedule 2026** Google Sheet and hands the page the upcoming services. It reads the month tabs and the table on the Rotation tab (not the notes under it). The Away tab is never sent, so nobody sees who's out of town. It also takes the page's "I'll be out" reports, adds them to the Away tab, and emails you.
- **The page** (`index.html`, plus the logo, icons, and `manifest.webmanifest`). It's hosted on GitHub Pages at <https://davidluttrull.github.io/grace-music/>, the same way as the attendance page. The church site forwards <https://gracetoanderson.com/musicschedule> there, and that's the address volunteers use.

Volunteers don't need a Google account. Anyone with the link can see the schedule, which is the same as sharing the Google Doc by link today.

The same script also runs the **Songs** and **Song Log** tabs, the order of service builder (`builder.html`), the song packet page (`packet.html`), the schedule editor for phones (`edit.html`), and the music on the team iPads (the Grace Music app). The music leader guide (`leader-guide.html`) explains the weekly steps for whoever leads music. A second, separate script in your personal Google account (`EmailHelper.gs`) makes the weekly team email. Each has its own section below.

## 1. Add the script to the Sheet

1. Open **Music Schedule 2026**, then **Extensions → Apps Script**.
2. Click "Untitled project" at the top and rename it **Music Schedule**.
3. Delete the few lines in `Code.gs` and paste in the entire contents of this folder's `Code.gs`.
4. Click the save icon.

## 2. Deploy it

1. Click **Deploy → New deployment**.
2. Click the gear icon next to "Select type" and choose **Web app**.
3. Fill in:
   - **Description:** `v1`
   - **Execute as:** **Me**
   - **Who has access:** **Anyone**
4. Click **Deploy**. Google asks for permission the first time: click **Review permissions**, pick your account, then **Advanced → Go to Music Schedule (unsafe) → Allow**. The warning appears because you wrote the script yourself. It asks for access to your spreadsheets, which the Music Schedule menu uses to fill in names.
5. Copy the **Web app URL**. It ends in `/exec`.

To check it, open that URL on your phone. You should see text that starts with `{"services":`. (Your Mac's browser has refused to open these script links before, so use the phone.)

**If "Anyone" isn't in the list**, the school's Google account doesn't allow public web apps. In that case, make a copy of the Sheet under the church account (**File → Make a copy**) and do steps 1 and 2 in the copy. After that, the copy is the one to edit.

## 3. Connect the page

Near the bottom of `index.html`, find the line that starts with `const API_URL =` and put the `/exec` URL between the quotes. Then publish the page to GitHub Pages (Claude can do this part).

The same URL is also in `builder.html`, `packet.html`, and `edit.html` (`const API_URL =`), in `EmailHelper.gs` (`const FEED_URL =`), and in the Grace Music iPad app. They must all match.

You only do this once. Deploying a new version of the script later keeps the same URL.

## 4. Share it with volunteers

Send the page's address, <https://gracetoanderson.com/musicschedule>. Each volunteer types their name once, and the phone remembers it. Saving the page to the home screen adds a **Music** icon:

- **iPhone:** open the link in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open the link in Chrome, tap **⋮**, then **Add to Home screen**.

## How it works

- **My Dates** lists every upcoming service where the volunteer's name appears, with their roles ("Synth", "Congregational Singers Alto", "Slides"). Tapping a date opens the full service. A date where they're on the schedule but not in the Rotation tab for that week (a swap or a sub) gets a yellow "Not your usual week" tag. If only some of that day's roles changed, the tag names them ("Leading Singing: not your usual week"). Offering, Special, Special 2, and one-time services aren't in the rotation, so they never get the tag.
- **Add to Calendar** (under each date) opens Google Calendar with the event filled in; the volunteer taps Save. **Add all my dates to my calendar** (at the top) downloads a calendar file with every date they're serving, which an iPhone opens in its Calendar app. Events start at 10:30 AM (Sunday AM, 90 minutes), 6:00 PM (Sunday PM, 75 minutes), and 7:00 PM (Wednesday, 60 minutes). The times are in `SERVICE_TIME` in `index.html`.
- **I'll be out** (under each date) asks the volunteer to confirm, then adds a row to the Away tab for that one service. Their name turns red on the schedule and you get an email. The date shows **Out**, with an **Undo** button that removes the row and emails you again.
- **All Services** shows every upcoming service as a card, with buttons to show only Sunday AM, Sunday PM, or Wednesday. The volunteer's own name is highlighted.
- **Rotation** shows the regular lineup for the 1st through 5th week of the month, opening on the coming Sunday's week. Volunteers who've typed their name under My Dates also see "Your regular spots", every week they're in the rotation. It comes straight from the Rotation tab, so editing that table updates the page. Only the table is shared; the College students and Backup singers notes under it stay in the Sheet, as long as there's a blank row between the table and the notes.
- **Service Notes** from the Sheet show in a blue band at the top of each service in All Services, and in blue under the date in My Dates. They're also added to the calendar event's title.
- Services stay on the page through the day after they happen, so Sunday night still shows Sunday.
- The page loads fresh data every time it opens, so edits to the Sheet show up right away. If a phone has no signal, it shows the last copy it loaded and says so.

## Editing the Sheet

Gray names come from the Rotation tab. To change one week, type a name over it. The cell turns bold on yellow so you can see what you changed. Typing over a gray name only affects that one cell; the rest of the month still follows the rotation.

The **Music Schedule** menu (it appears a few seconds after the Sheet opens) has three items:

- **Reset selected cells to rotation:** select one or more cells you changed and click this to bring back the rotation names. You can select a whole block, or the whole tab; song, offering, special, and notes cells are left alone.
- **Add next month:** makes the next month's tab (for example **Jan 2027**) right after the latest one. Its dates fill in, every name comes from the rotation, and songs and notes start blank. The page finds the new tab on its own; you don't need to redeploy.
- **Update song list:** fills the Song Log from the month tabs' songs right now, instead of waiting for the nightly run. See "Song list" below.

The first time you use the menu, Google asks for permission the same way it did in step 2.

- **Names:** type full names ("Eloise Foote") when you can. The page also recognizes the short forms you've used before, such as "E Foote" or "Eliana W". Several people in one cell can be separated by &, a comma, or /.
- **Service Notes** is the blue row at the top of each service (Sunday AM, Sunday PM, and Wednesday). Use it for anything the team should know about that service, such as "Lord's Supper" or "Hispanic Ministry Highlight Service". Leave it blank for a normal service. **Add next month** clears it for the new month.
- **Cancelling a service:** type a Service Note that starts with "Cancelled" (for example "Cancelled – snow"), or one like "No Regular Evening Service – Harvest Family Night". In the Sheet, the note turns red and that service's column turns gray with the names crossed out. On the page, the service is marked the same way, the Add to Calendar and I'll be out buttons go away, and Add all my dates skips it. Clear the note to bring the service back.
- **One-time services** (such as Christmas Eve) go below the Wednesday block, after a blank row. The header row has the service's name in column A, column B empty, and the date in C. Under it come a **Time** row ("6:00 PM" or "6:00-7:15 PM"), Service Notes, and the same role rows as Sunday morning. Names are typed in; there's no rotation for these. The December tab has a Christmas Eve block set up this way. On the page it shows like any other service, with its time, and its Add to Calendar button appears once Time is filled in. **Add next month** leaves one-time services out of the new month. To add another one, ask Claude, or copy the Christmas Eve block. A copy made by hand works on the page, but its red away and cancelled colors won't follow it in the Sheet.
- **Offering and Special** can hold any text, such as "Men's Quartet (David Luttrull Lead)". Anyone named in it gets that date in My Dates.
- **Special 2** is for a Sunday with two specials; leave it blank the rest of the time. It works like Special: the person shows up in My Dates, and the builder adds a second Special line right after the first. In the builder, use ● (not ✕) to leave it off one week's sheet; a removed line comes back while Special 2 has something in it.
- **Away tab:** each row is a name, a From date, an optional To date, an optional Service, and a note. Leave To blank for one day. Put Sunday AM, Sunday PM, or Wednesday in Service to mark just that service, or leave it blank for every service. Rows the page adds have a note starting with "Volunteer page". To clear one, delete the row.
- Don't rename the service labels (Sunday AM, Sunday PM, Wednesday) or the "Week" rows, and keep column B empty on each service's header row. The script uses them to find each block.

## Schedule editor (phone)

For quick changes away from a computer, open **davidluttrull.github.io/grace-music/edit.html** on your phone. It asks for the order of service code once; the phone remembers it. On an iPhone, tap Share → **Add to Home Screen** to open it like an app.

- The buttons across the top are the upcoming services. Pick one to see every row the Sheet has for it, blank ones too: Service Notes, the accompanists, songs, offering and special, singers, and media.
- Tap a name box to open a list to pick from: who the rotation has that week, who usually has that job, the sub lists from the Rotation tab, and the others in that section (Congregational Singers, Media, and so on). **Show everyone else** lists the rest. Anyone on the Away tab is tagged **Out**. Type in the search box to find a name, or to use a name that isn't on any list. **Leave blank** empties the spot. Song boxes work the same way: type a number or part of the title and pick from the Songs tab. Service Notes is a plain text box; tap **Done** (or another box) to save it.
- A pick saves to the Sheet right away and shows **Saved ✓**.
- **Rotation** under a box means it's still the rotation name. If you change it, the box says **Changed · rotation has** and the name the rotation would have that week, with a **Use rotation** link that puts that name back (the same as the Sheet's Reset menu item, for that one cell).
- The sub lists come from the lines under the table on the Rotation tab, one list per line, written as a label, a colon, and names separated by commas, like `Backup singers (call for last-minute fills): Carrie Warner, Amber Foote`. "Seth & Kendall Plew" counts as Seth Plew and Kendall Plew. A list whose label says "singers" only shows on singer rows; any other list shows on every name box. Lines without a colon are left alone, so notes there are fine.
- Anyone on the Away tab for that service shows in a red bar at the top, and their box turns red.
- If someone changed a box in the Sheet after the editor loaded, your change isn't saved; the box shows their value and says so. Type yours again to replace it. **Reload** gets the latest from the Sheet, and the page reloads on its own when you come back to it after a minute.
- The builder's **Edit schedule** button (**Schedule** on a narrower window) opens the editor on the same service.
- Song changes reach the Songs tab's Last Sung column with the nightly song list update (or **Update song list** in the menu).

## Updating the script

When `Code.gs` changes, paste the new version into Apps Script and save, then reload the Sheet. That's all the menu and the Songs tab need. If the change touches anything the web pages, the email helper, or the team iPads use (the volunteer page, the builder, Save PDF, the song packet page, the schedule editor, or the iPads' music), also click **Deploy → Manage deployments**, click the pencil icon, choose **New version** under Version, and click **Deploy**. Don't use **New deployment**, because that creates a new URL and the pages and the email helper would stop reaching the script. (If that ever happens, put the new URL in every place listed in step 3, including the iPad app.)

### Code.gs from the Mac

`scripts/deploy.sh` does the paste and the new version in one step. It uses Google's `clasp` tool, run through Deno, so the Mac needs Deno and nothing else.

Setting it up (one time on each Mac):

1. Open script.google.com/home/usersettings with the account that owns the Sheet and turn on **Google Apps Script API**.
2. In Terminal, in the `Music Schedule` folder, run `scripts/clasp.sh login` and sign in with that same account. The sign-in is kept in `~/.clasprc.json` on this Mac. Anyone who can read that file can change the script, so don't copy it anywhere.
3. In the Apps Script editor, open **Project Settings** and copy the **Script ID**. Save it in a file named `.clasp.json` in this folder: `{"scriptId": "the ID", "fileExtension": "gs"}`. That file is in `.gitignore` and stays off GitHub.
4. Get the project's settings file once: run `scripts/clasp.sh pull` in an empty folder that has a copy of `.clasp.json`, then copy `appsscript.json` from there into this folder. If the pull brings down any file other than `Code.gs` and `appsscript.json`, stop: a push would delete it from the project.

After that:

- `scripts/deploy.sh` runs the checks in `tests/`, sends `Code.gs` and deploys a new version to the same address. If a check fails, nothing is sent. `EmailHelper.gs` belongs to another project and is never sent. The new version is described with the last commit message that changed `Code.gs`; to describe it yourself, add it in quotes: `scripts/deploy.sh "Pencil marks fix"`.
- `PUSH_ONLY=1 scripts/deploy.sh` sends `Code.gs` without a new version. That's enough for a change to the Sheet's menus.
- `deno run --allow-read tests/all.js` runs the checks alone. They try `Code.gs` on the Mac, with stand-ins for Google's services: how songs are matched to PDFs, the iPads' song list stamp, and the shared Pencil marks. The last line says **All passed** or names what failed. Pasting by hand skips them, so run them first.

## Turning on "I'll be out" (one time)

1. Paste the new `Code.gs` into Apps Script and save.
2. In the function dropdown next to **Debug**, pick **sendTestEmail** and click **Run**. Google asks for permission again, this time to send email as you. Allow it, and check that the test email arrives.
3. Click **Deploy → Manage deployments**, click the pencil icon, choose **New version**, and click **Deploy**.

Emails go to the account that owns the script. To send them somewhere else, open **Project Settings** (the gear icon), and under **Script Properties** add `NOTIFY_EMAIL` with the address.

Anyone with the page's link can press "I'll be out", but only for names that are on that service, and every report emails you. If someone misuses it, delete their rows on the Away tab.

## Song list

The **Songs** tab lists every congregational song, and the **Song Log** tab behind it records each time one was sung. They replace the dates on the old Grace Song Schedule sheet, which is still there, unchanged.

### Turning it on (one time)

1. Paste the new `Code.gs` into Apps Script and save.
2. In the function dropdown, pick **setupSongList** and click **Run**. Google asks for permission again, this time to run on a schedule. Allow it. This updates the song list now and every night around 2 AM.

You don't need a new deployment for this; the update runs inside the Sheet, not through the web pages.

### The Songs tab

- **#** and **Song**, then **Last Sung**: the song's most recent date in the log, including dates already on the schedule. It uses the old sheet's colors: dark navy for over a year ago, blue for 200 days, green for 90, yellow for 45, light red for the last 45 days, and white for today or later (already scheduled).
- **12 mo**: how many times it was sung in the last 12 months. The more often, the darker green.
- **Category**, **Notes** (including when a song was introduced), and **Removed**.
- **Other names**: other ways a title gets typed on the schedule, separated by semicolons ("Amazing Grace (Chains Are Gone)"). Only needed when a song doesn't match on its own.
- The songs are in five sections: **Hymns** by number, **Majesty Hymnal** by number, **Modern Songs** A–Z, **Christmas**, and **Removed**. A song goes under Majesty Hymnal when it has no Rejoice number and its Notes start with the Majesty number ("Majesty 345"). Checking **Removed**, changing a song's **Category** to or from Christmas, or typing or clearing a Majesty note moves it to the right section right away. Put the reason in Notes.
- To add a song, type it in the rows under **Add new songs below this line** (the number if it has one, the title, and a category). It moves into place the next time the list updates.
- Don't type in Last Sung or 12 mo; they're formulas.

### How songs get logged

Every night, and whenever you click **Music Schedule → Update song list**, the script reads the Songs rows (Song 1–5 and Closing) from every month tab and rewrites the Song Log's schedule rows. Changing a song in the schedule fixes the log the next time it runs. Cancelled services are skipped. Deleting an old month tab doesn't erase its songs from the log.

It matches by hymn number, but a hymn whose title matches wins, so "475 I'd Rather Have Jesus" still finds 474. Songs without a number are matched by title, modern songs first. Anything it can't match is highlighted yellow on the Song Log: either add the way it was typed to the song's **Other names**, or add the song if it's new. Entries that aren't songs, like "Congregational Favorites", just stay highlighted.

The history from the old sheet is on the Song Log with the source "Imported". You can add a missed date by hand: type the date in A and the song as you'd write it in **As written** (F), and the next update matches it.

## Weekly song email

A helper script in your personal Google account (dmluttrull@gmail.com) makes the weekly team email for you as two Gmail drafts, one for each half of the team, the same as the two emails you've been sending. It never sends anything: you add your personal touch and send both.

When you click **Make email drafts** in the builder, it makes the drafts for that Sunday. Each draft has:

- "Good afternoon," and your personal note from the builder (or "Hope you've had a great week!").
- **Notes**: no-service and Lord's Supper notes from Service Notes, anything unusual in Sunday's saved order (the choir led by Kevin Plew, a missionary presentation, Communion, a baptism), any song marked *New*, and your extra notes from the builder. If there's nothing, it says "This coming Sunday is a normal order of service."
- **Next Sunday**: the instrumentalists, offering, and special (and Special 2, if there is one). **Two** and **Three Sundays Out**: offering and special, with that Sunday's Service Notes next to the date, or "TBA".
- Your Gmail signature.
- The email is laid out in the church's greens, like the volunteer page: a heading with the date, your greeting and Notes, **this Sunday's order of service** (morning and evening, with song numbers, verses, each morning song's arrangement, and the team credits, as on the printed sheet), and the upcoming assignments. On a wide screen the order of service and the assignments sit side by side under the notes; on a phone (or a mail app that can't do columns) everything is one column. A service you haven't saved in the builder is left out of the body; the attachment still has it. Your personal touch goes in the draft as usual.
- Attached: this Sunday's `YYYY-MM-DD_Musicians Order of Service.pdf` (the two-sided copy with arrangements; if you didn't save one, the regular `YYYY-MM-DD_Order of Service.pdf` instead) and `YYYY-MM-DD_AM.pdf`, and next Sunday's `YYYY-MM-DD_AM.pdf`, taken only from that date's month folder in Orders of Service (for example 2026 → 11_November). A file with the same name anywhere else, such as one someone else shares with the account, is never attached. Anything that isn't there yet is listed on the page that opens after **Make email drafts** (or in the "drafts are ready" email, if the weekly run is on), so you can attach it by hand.

### Setting it up (one time)

1. Share the **Orders of Service** folder from your school Drive with dmluttrull@gmail.com as a Viewer. (Done.)
2. Signed in as **dmluttrull@gmail.com**, go to <https://script.google.com> and click **New project**. Name it **Song Email**.
3. Delete what's in `Code.gs` and paste in this folder's `EmailHelper.gs`.
4. Click **Project Settings** (the gear), check **Show "appsscript.json" manifest file in editor**, go back to the editor, open `appsscript.json`, and replace it with this folder's `EmailHelper.appsscript.json`. Save. This also turns on the **Gmail** service (it shows under **Services** in the left sidebar), which the helper uses to find old drafts and add your signature.
5. Pick **setupEmailHelper** in the function dropdown and click **Run**. Allow the permissions (Gmail, Drive, Sheets, connecting to the Music Schedule, and running on a schedule); click **Advanced → Go to Song Email (unsafe)** if Google warns you. It makes a **Song Email Lists** sheet in your personal Drive with the two lists from your last song email; the Execution log has its link. Open it and check the lists.
6. Click **Deploy → New deployment**, choose **Web app**, set **Execute as: Me** and **Who has access: Anyone**, and click **Deploy**.
7. Pick **builderLink** and click **Run**. Copy the **Builder link** from the Execution log.
8. In the builder, open a Sunday, click **Make email drafts** in the **Team email** box, and paste the link. That computer remembers it. To replace it later, click **Change email link** next to that button.

### Each week

1. Make the order of service in the builder. In the **Team email** box at the bottom, write your personal note and any extra notes (one per line), then **Save**.
2. Click **Save PDF** (it saves the PDF into that month's folder in Orders of Service for you), and make the song packet on the **Song packet** page (it saves `YYYY-MM-DD_AM.pdf` there for you).
3. On Tuesday, once the PDFs are in the folder, click **Make email drafts** in the builder. It saves first, then opens a page that says what was attached.
4. Open Gmail → Drafts, look both over, and send them.

**Make email drafts** replaces drafts already made for that Sunday, so use it before you edit the drafts, not after. To change who gets the email, edit the Song Email Lists sheet. To run it without the builder, run **makeDraftsNow** in the Song Email project.

The builder link has a private key at the end, stored as **HELPER_KEY** under the Song Email project's **Project Settings → Script Properties** (next to **LISTS_SHEET_ID**, which points to the Song Email Lists sheet). If the link ever gets out, delete **HELPER_KEY**, then run **setupEmailHelper** and **builderLink** again for a new link. On each computer that uses the builder, click **Change email link** in the **Team email** box and paste the new link.

The helper also needs the builder's order code, because the schedule's public feed leaves out your email notes. In the same **Script Properties**, add **ORDER_CODE** with the code the builder asks for when you save.

To have the drafts made automatically every week instead, set `DRAFT_DAY` at the top of `EmailHelper.gs` to a day (`'TUESDAY'`) and run **setupEmailHelper** again. That weekly run leaves drafts alone if they were already made that week, and emails you when they're ready. Set it back to `''` and run **setupEmailHelper** to turn it off. Either way, your lists stay as they are.

## Order of service builder

The builder makes the printed order of service from the same Sheet. Open <https://gracetoanderson.com/musicorder> on your computer. It forwards to <https://davidluttrull.github.io/grace-music/builder.html>, and it's laid out for a computer screen, not a phone. The top bar stays on one line: on a narrower window the "Order of Service" title is hidden, and the **Song packet** and **Edit schedule** buttons shorten to **Packet** and **Schedule**. The **leader guide** link is at the bottom of the page.

### Turning it on (one time)

1. Paste the new `Code.gs` into Apps Script and save.
2. In the function dropdown, pick **setupOrderCode** and click **Run**. Open **Execution log**: the last line reads **Order of service code: 123456** with your own number. Keep it; the builder asks for it the first time you save, and that computer remembers it. Running it again shows the same code.

   To skip typing it on a new computer or phone, open a page with `#code=` and the code on the end, like `builder.html#code=123456` (it works on `edit.html` and `packet.html` too). The page saves the code and takes it back out of the address bar. The part after `#` stays in the browser and never reaches GitHub. Keep that link private, since anyone who has it can save orders and change the schedule.
3. Click **Deploy → Manage deployments**, the pencil icon, **New version**, then **Deploy**.

To change the code, edit **ORDER_CODE** under **Project Settings → Script Properties**. The song packet page, the schedule editor, **Change who's on**, and the email helper use the same code. Each computer remembers it, so after a change the pages ask for the new one; put the new code in the email helper's **ORDER_CODE** too (see "Weekly song email").

**Save PDF** saves to Drive through the script, so it needs the Drive permission from the song packet setup (steps 2 and 3 under "Song packet", below). If the song packet page already works, Save PDF only needs the newest `Code.gs` pasted in and a **New version** deployed. Until then, Save PDF downloads the PDF instead.

### Each week

1. Pick the date at the top, and the sheet size next to it: **3 per page** (third sheet, 3⅔ × 8½ in, the default), **2 per page** (half sheet, 5½ × 8½ in), **6 per page (Wed)** (3⅔ × 4¼ in, three across and two down, the default for Wednesdays), or **3 per page, 2-sided** (see below). Wednesdays and other sheets each remember their own size. In the date list, AM, PM, and Wed name the services on that date, and a ✓ means it's saved. A Sunday sheet has the morning and evening services; a Wednesday or a one-time service gets its own sheet. Cancelled services are left off.
2. Each service starts from its default order with that week's songs, prelude, offering, special, and team filled in from the Sheet. Those show in gray with "from Song 1" (or similar) beside them. Type over one to change it on this sheet only; clear it to go back to the Sheet's value. Changes in the Sheet show up in the builder until you type over them.
3. Add verse notes ("all 4", "1, 3-4") in each hymn's Verses box. Hymn numbers and a "*New*" at the start of a song title come from the Sheet automatically.
4. Drag ⠿ to reorder within a service; a line shows where the item will land. **Add** puts in a hymn, special song, choir, missionary presentation, Scripture reading, Communion, and more, just above the closing song. ● leaves an item off the sheet without deleting it; ✕ removes it.
5. **Change who's on**, at the bottom of each service, lists that service's accompanists, singers, and media from the Sheet. Type a new name over someone's (Chrome suggests names from the schedule and the Rotation tab's sub lists) and it saves to the Sheet as soon as you leave the box, the same as the phone editor. A changed box says who the rotation has, with **Use rotation** to put that name back. It uses the order of service code. Click **Save** afterward so the team iPads get the new name too.
6. The music leader prints in bold under each service's name ("Music Leader: David Luttrull"). Services with no leader in the Sheet (Sunday evening) have a Music leader box for it. **Show team credits** turns the Accompanists, Singers, and Media list on or off.
7. The preview shows one copy exactly as it prints. If a week runs long, the text shrinks a little to fit; if it still doesn't fit, the preview says so.
8. **Save** stores the sheet on the **Orders** tab, so you can finish it later or on another computer. Until you save, changes are kept on the computer you're using. The team iPads show each service's order as it was last saved, so save again after any change.
9. **Print** prints two, three, or six copies on one landscape letter page; cut them apart. Use Chrome, leave Scale at 100%, and turn off Headers and footers. For a PDF to keep, use **Save PDF** instead.
10. **Save PDF** makes a PDF of one copy, on a page the size of that sheet, and saves it straight into Google Drive: **My Drive → Grace → Orders of Service → 2026 → 11_November** (the year and month of that sheet's date; a missing year or month folder is made for you). A Sunday sheet is named like "2026-11-01_Order of Service.pdf" (the weekly email attaches the two-sided musicians' copy if there is one, otherwise this). A Wednesday is "2026-11-04_Wednesday Order of Service.pdf", and a one-time service uses its name ("2026-12-24_Christmas Eve Order of Service.pdf"). Saving again replaces the older copy (it goes to the Drive trash). It takes a few seconds, uses the same code as **Save**, and the bar at the top says where it went. It doesn't save the sheet itself, so click **Save** too. If it can't reach Drive, the PDF downloads instead; put it in the month folder by hand so the email finds it. The PDF is a sharp picture of the sheet (about 400 dpi), so it prints cleanly, but its text can't be selected.

**Cancelling Sunday evening:** check **Cancelled** at the top of the Sunday Evening section and type a reason if you have one ("Thanksgiving Dinner"). The sheet prints "No Service – Thanksgiving Dinner" under Sunday Evening in place of the service. **Save** writes the same text to Sunday PM's Service Notes row in the Sheet, so the Sheet and the volunteer page show the service as cancelled too. It works the other way as well: a Sunday PM note you type in the Sheet that starts with "No Service" or "Cancelled" shows up checked in the builder, with the rest of the note as the reason. Uncheck Cancelled and Save to clear the note and bring the service back; its order is kept.

**3 per page, 2-sided** puts Sunday morning on the front and Sunday evening on the back, so the morning has room for how each song is played. With this size picked, every morning song gets a box under it for the arrangement ("Verse 1, Chorus, Verse 2, Chorus, Bridge 2x, Tag…"); it prints in small type, indented under the song with a thin line on its left. You can write it out ("Verse 1, Chorus…") or use the usual road-map codes (`V1 · PC · C · V2 · C · B 2x · Tag`, with `Ref` for a hymn's refrain); when codes are used, a small key at the bottom of the front says what they mean, listing only the ones on that sheet. A list of all the codes sits at the top of the builder whenever this size is picked, so you don't have to remember them. The builder remembers each song's arrangement when you **Save**: the next time that song is on a two-sided sheet, its box starts with the arrangement from last time and says "Last used 11/1". Edit it to change it for that Sunday, and your edit becomes the one remembered. (They're kept on the Orders tab as "template|Arrangements".) The boxes and notes only show with this size; switching back to 3 per page keeps what you typed but leaves it off the sheet. **Print** makes two pages, the fronts and then the backs: in Chrome's print window turn on **Two-sided** and pick **Flip on short edge** (if the backs come out upside down, use **Flip on long edge** next time). It's the same order as the regular 3 per page, just a different size: to print a musicians' copy and a congregation copy, print once on two-sided, then switch the size to 3 per page and print again. Your edits carry over and the arrangements are left off. **Save PDF** makes a two-page PDF, front then back, named "2026-11-08_Musicians Order of Service" so it doesn't replace the regular "2026-11-08_Order of Service" in Drive. That's the copy the weekly team email attaches and the team iPads show. A sheet with no evening service prints as a normal 3 per page.

**Make this the default** saves a service's current order as the starting point for every new sheet of that kind (Sunday morning, Sunday evening, Wednesday, or one-time services). Verses and changed schedule values aren't carried into the default. **Start over** throws away this sheet's changes to that service and starts from the default again.

### Custom sheets

For a service that isn't in the Sheet, such as a date before November or a sheet you want to set up by hand, open the date list and pick **New custom Sunday…** or **New custom Wednesday…** at the bottom, under "Custom (not from the schedule)". A date box appears next to the list, set to the coming Sunday or Wednesday; change it to any date.

A custom Sunday has a morning and an evening service, the same as a regular Sunday sheet. Each service starts from its default order, but nothing comes from the schedule: type the songs and verses into the items, and fill in the **Team** box at the bottom (music leader, accompanists, singers, media, and an optional service note). Items that are left blank, like an unused hymn, don't print. Prelude and Announcements / Prayer fill in from the Prelude and Song Leader boxes. Wednesdays get the Wednesday look and 6 per page.

Save works the same way. Saved custom sheets, and ones you've started on this computer, are listed by date in the same section of the list. If you change a saved custom sheet's date, the copy under the old date is removed the next time you save.

Don't edit the Orders tab by hand; the builder reads and writes it.

## Song packet

The song packet page puts together the week's `YYYY-MM-DD_AM.pdf` for you. You pick which PDF to use for each song, and it combines them into one file in the right month folder. Open it from the **Song packet** button in the builder, or go to <https://davidluttrull.github.io/grace-music/packet.html>. It uses the same code as the builder.

### Turning it on (one time)

1. Paste the new `Code.gs` into the Sheet's Apps Script and save.
2. In the left sidebar, click **+** next to **Services**, pick **Drive API** (leave the version on v3), and click **Add**.
3. In the function dropdown, pick **setupSongPackets** and click **Run**. Google asks to let the script see and add files in your Drive. Allow it. The Execution log then says how many PDFs it found in Song PDFs.
4. Click **Deploy → Manage deployments**, the pencil icon, **New version**, then **Deploy**.

### Each week

1. Pick the service at the top. It starts on the coming Sunday morning. For a Sunday that isn't in the Sheet or the builder yet, pick **Another date…** at the bottom of the list.
2. Each song in that Sunday's order of service gets a row of choices: every PDF in Song PDFs (all its folders) whose name matches the song's title. If there's no order of service yet, the songs come from the Sheet. Each choice shows its first page, its folder, and how many pages it has.
3. Click a first page to see the whole PDF up close. **‹** and **›** (or the arrow keys) step through that song's choices, and **Use this one** picks it. You can also click the round check on a choice. Down the left side of the close-up view is a list of the song's PDFs, each with its first page, name, folder, and page count (or the pages in use); the one picked says **✓ Chosen**. Click one to look at it. On a narrow window the list is hidden. The page remembers your pick for each song, so the next time that song comes up, the same PDF is already checked. A song with only one PDF is checked for you.
4. If a PDF has the song in more than one key or arrangement, use only the pages you want. In the close-up view, click a page to leave it out (click it again to put it back), or Shift-click to do a run of pages. You can also type the pages to keep in the **Pages** box at the top, like `4-6` or `1, 3`. **All pages** puts them all back. The choice and its page count show "pages 4–6 of 9," and the page remembers the pages along with the PDF for that song.
5. If the PDF you want isn't shown, type in **Find another PDF in Song PDFs** to search every file name, or click **Upload a PDF…** to use one from your computer. Uploaded PDFs are kept in Song PDFs → **Added from the packet page**, so they turn up next time. Move them into the right folder whenever you like.
6. **+ Add a song or reading** at the bottom adds something that isn't in the order of service, like a Scripture reading. Type its name to find matching PDFs, or search or upload as above. ↑ and ↓ move any item, and **Leave out** skips a song.
7. **Save to Drive** combines everything, in the order shown, into `YYYY-MM-DD_AM.pdf` in Orders of Service → 2026 → that month's folder, which is where the weekly email looks for it. A Sunday evening packet is `YYYY-MM-DD_PM.pdf`, a Wednesday is `YYYY-MM-DD_Wed.pdf`, and a one-time service uses its name (`2026-12-24_Christmas Eve.pdf`); the email only uses the Sunday morning ones. If that file is already there, the old copy goes to the Drive trash. **Download** saves the same PDF to your computer.

Reopening the same Sunday later shows what you saved: your picks, added items, and songs left out. If you add PDFs to Song PDFs while the page is open, click **Re-read Drive**. Otherwise, when the page opens it lists Drive as it was up to 10 minutes earlier once the iPads' refresh is on (**setupSongRefresh**, under "Team iPads" below), or up to six hours earlier without it.

A few publishers lock their PDFs against changes. The page can't copy those pages directly, so it puts them in as high-quality pictures instead. They print the same, but you can't select their text.

## Team iPads

The Grace Music app on the music team's iPads gets its music from this same script, through the same `/exec` address. This section covers only the script's side. How the app is built and put on the iPads is in the app's own notes.

### Turning it on (one time)

The song packet setup has to be done first (the **Drive API** service and **setupSongPackets**, under "Song packet").

1. Paste the new `Code.gs` into Apps Script and save.
2. In the function dropdown, pick **setupTeamApp** and click **Run**. The Execution log's last line reads **Team app key:** and a long key. Running it again shows the same key. It's kept as **TEAM_KEY** under **Project Settings → Script Properties**. Each iPad needs it once. Keep it private and never put it in a file in this folder (the folder is public on GitHub): anyone with the key can download the week's music, add PDFs to Song PDFs, and change the shared playlists and Pencil marks.
3. Pick **setupSongRefresh** and click **Run**. Allow running on a schedule if Google asks. The log says **Song PDFs are now read again every 10 minutes.** From then on, a PDF added or replaced in Song PDFs, or a change on the Songs or PDF Keys tab, reaches the iPads in about 10 minutes instead of up to six hours. Running it again replaces the schedule; it never adds a second one.
4. Click **Deploy → Manage deployments**, the pencil icon, **New version**, then **Deploy**.

To give the iPads a new key (if the key gets out), delete **TEAM_KEY** in Script Properties, run **setupTeamApp** again, and set the new key up on every iPad. The old key stops working right away. If an iPad says its key isn't right, set it up again with the key from the log. After 20 wrong keys in 10 minutes, the script turns every iPad away for 10 minutes.

### What the iPads get

- **The coming services**, from today through two weeks out. Each has its order as the builder last saved it (so click **Save** in the builder after a change), its Service Notes (a cancelled service shows as cancelled), and that day's order of service PDF from Orders of Service. For a Sunday that's the Musicians Order of Service if there is one, otherwise the regular one.
- **Each service's songs.** Once its song packet is saved, they're the PDFs and pages picked on the song packet page. Until then the script picks for each song: the PDF the packet page last used for it, or else the best match in Song PDFs → **Congregational Music** (a 4-part or hymn copy in the original key comes first). A song with no match is listed as missing, so a musician can add a PDF for it.
- **The song library**: every PDF in Song PDFs, grouped under the songs on the Songs tab by title and **Other names**. The **Secular Love Songs** folder and the Hymns of Grace book PDF are left out (the song packet page still lists them).
- **Each PDF's key**, from the PDF Keys tab if the file has a row there, otherwise from its name: "How Great Thou Art_CCLI-G_4 Part" is in G, and so are names with "(G)", "-lead-G", or "Key of G". A PDF whose name gives no key is taken to be in the song's original key.

The iPads check for a new song list every few minutes, and the script answers "nothing changed" unless Song PDFs, the Songs tab, or the PDF Keys tab did.

### The PDF Keys tab

Use it for a PDF whose name doesn't say its key. Its columns are **Song PDF**, **Folder**, **Key**, **How the key was found**, and **Drive file ID**. The script reads only **Key** (C) and **Drive file ID** (E) and never writes to the tab. Write the key like `G`, `Bb`, or `F#m` (♭ and ♯ work too). The file ID is the part of the PDF's Drive link between `/d/` and `/view`. Changes reach the iPads at the next 10-minute refresh.

### PDFs added on an iPad

A musician can scan or choose a PDF for a song on an iPad. It's saved in Song PDFs → **From the iPads** (made the first time), named like "Amazing Grace_Lead Sheet.pdf", and every iPad lists it with that song's other PDFs within a few minutes. Nobody's music changes until they pick it.

It never becomes a song's automatic pick, because those come only from Congregational Music. To make it the song's usual PDF, move it into the right Congregational Music folder. To get rid of it, delete it. The iPads can add 40 PDFs a day, each up to 15 MB. The song a PDF was added for is kept as a `songOf|` entry in Script Properties, so it stays with that song even if its name would match another.

### Playlists

A playlist made on one iPad goes to every iPad at its next sync. Each one is a `playlist|` entry in Script Properties, with up to 60 songs. To delete a playlist, delete it on an iPad.

### Pencil marks

Each page of music can have marks in two layers: the team's, which every iPad shows, and one person's own, which follows that person to whichever iPad they pick up. (Each iPad is set to a person in the app's Settings; with nobody set, its own marks stay on that iPad.) The script keeps the shared marks:

- Each page's marks for one layer are a small file in a Drive folder named **Grace Music Pencil Marks**, in My Drive of the account that owns the script. The script makes the folder the first time someone saves marks and keeps its ID as **MARKS_FOLDER** in Script Properties. If the folder is deleted, the next save makes a new one, and the marks that were in the old one are gone.
- The **Pencil Marks** tab (also made with the first save, at the end of the tabs) has one row per page and layer: **Layer**, **PDF**, **Page**, **Rev**, **Drive file**, **Saved**, and **iPad**. **Rev** goes up by one with every save, and **marksRev** in Script Properties holds the newest; the iPads use it to fetch only what changed. Don't edit the tab or the folder by hand.
- If two iPads mark the same page at the same time, nothing is lost: the second iPad gets the first one's marks and adds its own strokes to them.
- The names an iPad offers for "whose marks" are added from any iPad and kept as **marksPeople** in Script Properties, up to 60 names. When the list is full the iPads say so; ask Claude to take old names off.

The page's memory is kept in the Sheet script's **Script Properties**: one `pick|…` entry per song (the PDF, and pages, picked for it) and one `packet|…` entry per saved packet (packets older than 120 days are forgotten on their own). Leave those alone; deleting a `pick|` entry only means that song's PDF isn't checked for you next time. The team iPads use the same entries: a saved packet is what the iPads show for that service, and before it's saved, each song's `pick|` is their first choice. PDFs over 15 MB (such as whole hymnals) are left off the choices.

## Music leader guide

`leader-guide.html` is a step-by-step guide for whoever leads music: **Prepare a Sunday** (builder, Save PDF, song packet, team email, printing) and **Plan two months** (adding month tabs, names, songs, and notes in the Sheet). The **leader guide** link at the bottom of the builder and the **Help** link on the song packet page open it, or go to <https://davidluttrull.github.io/grace-music/leader-guide.html>. It doesn't use the script, so there's nothing to set up. When a step in the builder or song packet page changes, update the guide too.

## What the script keeps, at a glance

Codes and keys are never written here. They're in Script Properties and the private admin guide.

**Tabs in Music Schedule 2026**

- **Month tabs** (Nov 2026, Dec 2026…): the schedule. **Add next month** makes the next one.
- **Rotation**: the regular lineup, with the sub lists under it.
- **Away**: who's out. The volunteer page adds and removes rows, but never shows them; only the schedule editor and **Change who's on** do, with the code.
- **Songs** and **Song Log**: the song list and every time a song was sung.
- **Orders**: the builder's saved sheets, default orders, and remembered arrangements. Made by the first **Save**.
- **PDF Keys**: keys for PDFs whose names don't say. Typed by hand; the script only reads it.
- **Pencil Marks**: the iPads' shared marks. Made by the first save of marks.

**Script Properties** (Apps Script → **Project Settings → Script Properties**)

- **ORDER_CODE**: the code for the builder, song packet page, schedule editor, and **Change who's on**. Made by **setupOrderCode**.
- **TEAM_KEY**: the iPads' key. Made by **setupTeamApp**.
- **NOTIFY_EMAIL** (optional): where "I'll be out" emails go, instead of the script's owner. Typed by hand.
- **MARKS_FOLDER**, **marksRev**, **marksPeople**: the Pencil marks folder, the newest save's number, and the names the iPads offer.
- `pick|…` and `packet|…`: the song packet page's memory.
- `playlist|…`: the iPads' shared playlists.
- `songOf|…`: which song a PDF added on an iPad belongs to.

Only the first three are yours to change. Leave the rest alone.

**Run-once functions** (pick one in the function dropdown and click **Run**)

- **setupOrderCode**: makes the order of service code and shows it in the Execution log.
- **sendTestEmail**: sends a test email and gets Google's permission to send email.
- **setupSongList**: turns on the nightly song list update.
- **setupSongPackets**: gets Drive permission and reads Song PDFs (needs the **Drive API** service).
- **setupTeamApp**: makes the iPads' key and shows it in the Execution log.
- **setupSongRefresh**: turns on the 10-minute Song PDFs refresh for the iPads.

Running any of them again is safe: the code and key stay the same, and a schedule is replaced, not doubled.

**Schedules** (Apps Script → **Triggers**, the alarm clock icon)

- **updateSongList**, every night around 2 AM (from **setupSongList**).
- **refreshSongLibrary**, every 10 minutes (from **setupSongRefresh**).

**Drive folders**

- **Song PDFs**: every song's music. The script adds **Added from the packet page** and **From the iPads** inside it.
- **Orders of Service**: the saved order of service PDFs and song packets, in year and month folders (2026 → 11_November).
- **Grace Music Pencil Marks**: the iPads' shared marks, made by the script in its owner's My Drive.
