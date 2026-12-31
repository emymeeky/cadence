# Cadence — Privacy Policy

_Last updated: 28 December 2026_

Cadence is a Chrome extension that queues prompts into Google Flow (and, for an AI movie, Grok if
you choose it), saves each result with an ordered file name, and turns a voice over and pictures (generated images, or your own footage)
into a video in its Studio. You sign in with Google to use it; the account record that keeps is
described below.

This policy describes everything the extension stores and everything it causes to leave your
computer. It is written against what the code actually does.

## What stays on your device

- **Your settings** — generation, pacing, saving, language and theme choices. Stored with
  Chrome's local extension storage. Not synced.
- **Your prompts and plans** — the text you paste into the Queue (prompts, your production
  script and the plan), so it is still there next time you open the panel.
- **Your voice over recording** — the audio file you add in Audio to video, kept in the
  extension's own browser database (IndexedDB) so it can be transcribed and loaded into the
  Studio, until you replace it.
- **Your footage** — in a Narrate over footage project, the videos, pictures and recordings you
  add as sources, with their trims, descriptions, transcripts and visual notes, kept in the
  extension's browser database and local storage.
- **Your character images** — the character images or character sheets you add, and their tags. The images are kept in the extension's browser database; the
  tags in local storage.
- **A record of the last run** — which prompts were sent, which images are ready, failed or
  saved, and an activity log, so the panel can show progress after it is reopened.
- **Which character images were already uploaded to each Flow project**, keyed by the
  project's id, so the same image isn't uploaded twice.
- **Which prompt made each saved file** — the file's path in your Downloads folder and a short
  fingerprint (hash) of its prompt, so a file already saved from the same prompt isn't made
  again.
- **Studio preferences and edits** — the look, voice over volume, subtitle style, export
  quality, and per-image changes you make (motion, transition, start time), keyed by the
  project title.
- **Your videos in progress** — each project's plan, transcript and settings, listed in the
  video picker so you can switch between them.
- **A subtitle font**, if you upload one in the Studio, kept in the extension's browser
  database so it is there next time.
- **Folders you let the Studio use** — when you choose a folder to export into, or the folder
  your runs are saved in, Chrome gives the Studio access to that folder, and Cadence keeps that
  permission in its browser database so you don't have to choose it every time. Chrome may ask
  you to confirm it again after a restart.
- **A device id** — a random id for this Chrome profile, used to keep an account on one device
  at a time (see "Google sign-in"). It is kept in local extension storage and in a cookie on
  labs.google (Flow's own site), so reinstalling Cadence in the same Chrome profile counts as the
  same device. Like any cookie on that site, Chrome sends it along with your requests to
  labs.google; it holds only the random id.

Files you open in the Studio (images, audio, plan, transcript), and the files in a run folder
you let it open, are read inside that browser tab only and are not uploaded by the Studio. The
videos and subtitle files the Studio exports are rendered on your computer by Chrome's own
encoder and saved to Downloads or the folder you chose.

None of this is readable by us. All of it is removed when you uninstall the extension.

## Transcription

Cadence turns your voice over (and, in Narrate over footage, the sound of your sources) into
text with word timings. Depending on your account, your device and what you choose, it does this in one of three ways:

- **On Cadence's server (the default for Pro accounts).** The recording is cut into pieces of a
  few minutes, converted to plain 16 kHz mono audio, and each piece is sent with your sign-in to
  Cadence's server (a Supabase Edge Function), which passes it to **Groq**'s speech-to-text API
  (Whisper) on Cadence's key and returns the words and their timings. Cadence's server does not
  store the audio or the words. Groq handles the requests under its own terms and privacy
  policy. To enforce the daily allowance, the server stores, per account and per day, the
  seconds of audio transcribed, and on the trial a random id for each recording transcribed (the
  trial allows two).
- **On your own Groq key (optional).** If you add a Groq API key, the same pieces go straight from
  your browser to Groq (api.groq.com) on your own Groq account, not through Cadence's server. The
  key is kept in Chrome's local extension storage on this computer and is sent only to Groq; you
  can remove it where you added it. Chrome asks your permission for Cadence to reach
  api.groq.com first.
- **On your computer.** The recording is transcribed inside the extension by a speech model
  (Whisper) running on your own graphics card or processor, and the audio is never uploaded.
  The first time, Cadence downloads the model's weight files (about 200 MB) from Hugging Face
  (huggingface.co) and your browser keeps them for next time. That download is an ordinary file
  request: it tells Hugging Face your IP address and that the model was fetched, and sends
  nothing of yours. Free accounts, and devices set to transcribe locally, use this way.

The transcript is saved in local extension storage with your project, and beside your images as
transcript.srt when a run saves them.

## Prompts for AI, built on Cadence's server

Cadence writes the prompts you give an AI (the plan prompt, and in Narrate over footage the
script, edit style and visual notes prompts) on Cadence's server. When a prompt is needed, the
panel sends the settings and material it is built from to Cadence's server with your sign-in,
and gets the prompt text back. That material is:

- for a plan: your voice over's transcript, your production script if you gave one, your plan
  settings (art style, timing, title, effects, edit style) and the tags and names of your
  characters;
- in Narrate over footage: each source's tag, file name, description, trim and length, its
  transcript with word timings, its visual notes and the things marked in it, your production
  script, and your instructions and saved edit style;
- for an edit style: the names or links of your sample videos;
- in AI movie automator: your script, your movie settings (art style, frame, pacing) and the
  characters, places and props you confirmed.

The server builds the text and returns it; it does not store any of it. In AI movie automator the
server also keeps, with your account, the days on which you asked for a movie prompt, so Cadence
can see which accounts use that feature. It keeps only the date, not your script or the prompt.
The prompt then goes where you send it: copied, pasted into an AI chat you pick, or sent to
Gemini on your own key (both below). A movie's list of characters, places and props is the
exception: Cadence's server normally has Google's Gemini API write it, on Cadence's key.

## Stickers, effects, sounds and music

The Studio's stickers, visual effects, transitions, sound effects and music come from Cadence's
server. When they are needed, Cadence asks for them with your sign-in and keeps a copy in the
extension's browser database, so each file is downloaded once. Nothing from your project is sent.
The server keeps how many files your account asked for each day, to stop the library being copied.

## Writing with Gemini on your own key (optional)

Audio to video can have Google's Gemini write the production script and image plan for you, on
your own Gemini API key from Google AI Studio. This is off until you add a key, and the
copy-and-paste prompt keeps working without one.

- **Your key** is kept in Chrome's local extension storage on this computer. It is sent only to
  Google, with each Gemini request, and never to us. Remove it from the Gemini key section at
  any time.
- **When you press "Write the plan with Gemini"**, Cadence first gets the plan prompt from
  Cadence's server (above), then sends it straight from your browser to Google's Gemini API
  (generativelanguage.googleapis.com). The reply is shown in the plan box and saved locally like
  a pasted plan. The Gemini request itself doesn't pass through Cadence's server.
- Google handles these requests under its own Gemini API terms and privacy policy. On Gemini's
  free tier, Google may use what is sent to improve its products; on a paid key it does not.
  If you'd rather not send the transcript to Google, copy the prompt into an AI chat of your
  choice instead.
- Chrome asks your permission for Cadence to reach generativelanguage.googleapis.com the first
  time you save a key, and the permission is given back when you remove it.

## AI chats you pick (ChatGPT, Claude, Gemini)

When you choose an AI chat to write a plan, a script, an edit style or visual notes, Cadence
opens that chat (chatgpt.com, claude.ai or gemini.google.com) in a new tab, in your own account
there, and pastes the prompt into its message box. The prompt is also put on your clipboard.

- In Narrate over footage, when you ask the chat to watch your footage or your sample videos,
  Cadence also **attaches those files** to the message (up to 500 MB each); larger files are left
  for you to drag in yourself.
- Cadence then **reads the chat's reply** on that page (the newest reply, and code blocks on the
  page if the reply is in one), so it can fill the plan, script, style or notes in for you. It
  reads only the tab it opened, not your other conversations, and passes only the reply on.
- Chrome asks your permission for each chat site the first time you pick it.

What you send this way is handled by that company under its own terms and privacy policy,
exactly as if you had pasted or attached it yourself.

## Text to video voice overs

In a Text to video project, the script you write is turned into a voice over by Google's Gemini
text-to-speech, through Cadence's own server, on Cadence's API key. You don't need a key of your
own.

- **When you press "Generate voice over"**, the script is sent from your browser to Cadence's
  server with your sign-in, in pieces of about a minute, along with the voice, delivery and pace
  you picked. The server forwards each piece to Google's Gemini API and returns the audio. Cadence's
  server doesn't store the script or the audio. Google handles the requests under its own Gemini
  API terms and privacy policy.
- **Usage.** To enforce the daily allowance (20 minutes on the trial, 60 minutes on Pro), the
  server stores, per account and per day, how many seconds of speech were generated and how many
  requests were made. It does not store the script or the audio.
- **Voice samples** played from the voice list are the same short sentence for everyone and are
  cached on the server; they contain nothing of yours.
- The finished voice over is saved in the extension's browser database and transcribed exactly
  like a recording you choose (see above).

## Rewording prompts Flow blocked

When Flow refuses some prompts for its content policy and you ask Cadence to reword them (or to
put your characters' tags into a plan's prompts, or to draft your script instructions), the
prompts involved, the narration they illustrate, their scene descriptions, and for script
instructions your sources' descriptions, transcripts and visual notes, are sent with your sign-in
to Cadence's server, which asks Google's Gemini API on Cadence's key and returns the new text.
Nothing of it is stored. To enforce the daily allowance the server stores, per account and per
day, how many prompts were reworded.

## Archive and stock pictures

When a plan asks for real pictures, Cadence searches for them with the plan's search words:

- **Archive photos** are searched straight from your browser on Wikimedia Commons
  (commons.wikimedia.org), and the chosen files are downloaded from there.
- **Stock photos and videos** are searched through Cadence's server, which asks **Pexels** on
  Cadence's key. The search words and the results are cached on the server for a day and shared
  by everyone (with no account attached), and the server stores, per account and per day, how
  many searches missed the cache. The chosen files are downloaded from Pexels.
- **A picture from Google Images**, in the Studio: Cadence opens Google Images on the beat's
  words in a new tab and adds a "Use this picture in Cadence" button to it. When you press it,
  Cadence downloads that picture from the site that hosts it and puts it on the beat. For that
  download, Chrome asks your permission for Cadence to reach websites, once.

## Google sign-in

When you **Sign in with Google**, Google confirms who you are to Cadence's account service,
which is hosted on Supabase. Cadence then keeps one record about you in that database:

- your Google account's email address, name and profile picture link
- your approximate country (a two-letter code such as NG or US), worked out on your computer from
  its time-zone setting each time Cadence opens
- your plan (free or pro) and, for a paid plan, when it ends
- if you subscribe to Cadence Pro, the subscription's status (on trial, active, cancelled…) and
  the customer and subscription ids Lemon Squeezy gives it
- when you first signed in and when you last opened Cadence while signed in
- the device id of the device the account is used on (an account works on one device at a time)
  and when it last moved to another device, to limit moves to three in 30 days
- how this copy of Cadence was installed (from the Chrome Web Store or loaded another way) and
  its version, and the id of the extension that last called Cadence's server features
- the extension id and version of each copy of Cadence that used the account in the last 90 days
  and when, to spot edited copies
- the days on which you used AI movie automator (the dates only)
- if you use Invite a friend: your invite code, who invited you and when, and the free months
  earned

The sign-in service (Supabase Auth) also logs, for each sign-in and session, the IP address and
browser it came from, as part of running and securing the sign-in. Cadence doesn't read these
for anything else, and the country above doesn't come from them.

Your sign-in session (access and refresh tokens issued by that service) is kept in Chrome's
local extension storage so you stay signed in. Cadence never sees your Google password.

Your prompts, character images, voice over recordings (unless transcribed on the server, above),
footage files, plans, Studio files, exported videos and run history are not sent to the account
service. Sign out from the account menu in the panel at any time.

## Account suspension

Accounts that break Cadence's terms, including accounts using a copy of Cadence that was not
installed from the Chrome Web Store, may be suspended. A suspended account's email address is
kept on a list of suspended addresses so it can't sign in again, and stays on that list even if
the account record is deleted.

## Cadence Pro payments

Cadence Pro (Audio to video and the Studio) is a paid subscription sold through Lemon Squeezy
(lemonsqueezy.com), which acts as the merchant of record: it takes the payment, handles sales
tax, and runs the free trial. When you press the upgrade button, Cadence opens Lemon Squeezy's
checkout page with your Cadence account id and your email address filled in, so the
subscription can be matched to your account.

You enter your card or PayPal details on Lemon Squeezy's page, not in Cadence; Cadence never
sees them. Lemon Squeezy handles them under its own privacy policy
(lemonsqueezy.com/privacy). Whenever your subscription changes (trial started, renewed,
cancelled, expired), Lemon Squeezy tells Cadence's account service, which updates the plan
fields listed above. You can manage or cancel the subscription from the account menu, which
opens Lemon Squeezy's customer portal.

**Paying in naira.** Accounts in Nigeria can also pay for Pro in naira through Paystack
(paystack.com), for a set number of days. When you press the pay button, Cadence's server
gives Paystack your email address and the amount, and opens Paystack's page. You pay there by bank
transfer, card or USSD; Cadence never sees your card or bank details, and Paystack handles them
under its own privacy policy (paystack.com/privacy). Cadence keeps a record of each payment: your
account and email address, the plan, the amount, how it was paid, Paystack's payment number and
the dates.

If you pay by card, Pro renews by itself, as the page says before you pay. For that, Paystack keeps
your card and gives Cadence's server a code that can only charge that card for Cadence. Cadence
keeps the code, the email address you paid with, the card's brand and its last four digits, never
the full card number. "Turn off automatic renewal" in the account menu deletes them from Cadence
and asks Paystack to forget the card. Bank transfers and USSD payments never renew.

The 7-day free trial on a naira card starts with a small card check (₦50), which Cadence asks
Paystack to give back at once. To keep it to one trial per person and per card, Cadence keeps your
email address, the card's brand, its last four digits and a code from Paystack that identifies the
card but can't charge it, also after the account is deleted. New trials are compared with these and
with the card brand and last four digits of earlier Lemon Squeezy checkouts.

**Gift Cadence.** If you pay for Pro and gift some days of it, you give Cadence your friend's email
address. Cadence keeps it with the gift (who sent it, how many days, its code, whether and when it was
accepted and by which account) so that each person can have one gift, and emails the gift through
Resend with your name and email address in it. Nothing else is sent to that address. If you accept a
gift, the person who sent it can see that you accepted and when it ends. A friend who doesn't use
Cadence can ask for their address to be deleted by email.

**Invite a friend.** If a friend enters your invite code and later pays for Pro, you both get a
free month. Cadence records which account invited which, and each free month given (with the
Lemon Squeezy invoice it came from); while a free month is in force, Cadence asks Lemon Squeezy
to pause the paid subscription. Creators who join Cadence's affiliate program do so on Lemon
Squeezy, under its terms.

## What happens in Google Flow

Cadence works inside the Google Flow tab you have open (flow.google.com or labs.google), in
your own Google account, the same way you would by hand:

- It **types your prompts** into Flow's prompt box and presses Generate.
- It **changes Flow's generation settings** (image or video, model, aspect ratio, duration,
  number of results) when you ask it to.
- It **uploads your character images** into your Flow project as references, and attaches
  them to the prompts that mention them, only when you use character references.
- It **reads the Flow page** to see which results have finished or failed, and their
  download links.
- When your plan has **video clips**, it switches Flow to Video → Frames once the images are
  saved, puts each clip beat's own image in Flow's Start frame, and sends that beat's motion
  prompt. Before that it **reads your Flow credit balance** from Flow's account panel and the
  cost Flow shows for a clip, so it makes only the clips your credits cover. The balance is only
  shown in the panel's activity log; it is not stored or sent anywhere.
- When you ask the Studio to **generate missing images**, it sends those images' prompts to
  your Flow tab the same way, and if no Flow project is open it opens Flow and starts a new
  project in your account for them.

What you send to Flow this way is handled by Google under Google's own terms and privacy
policy, exactly as if you had typed or uploaded it yourself.

To press Flow's Generate button, which does not respond to simulated clicks, Cadence uses
Chrome's debugger interface to send one real mouse click to that button. It attaches to the
Flow tab only for that click and detaches immediately. When it makes characters in Flow's
Characters tab, it also uses the debugger to keep the Flow page acting as the focused window while
a character is saved, because Flow only saves the name and description then. Chrome shows a
"Cadence started debugging this browser" notice while it is attached. If another extension has a
frame of its own in the Flow page, which stops Chrome from attaching, Cadence takes that frame out
of the page for that moment and puts it back. The debugger is not used to read pages, network
traffic or any other tab.

## What happens in Grok (optional)

In an AI movie automator project you can choose to make the pictures, the clips or both on Grok
(grok.com, run by xAI) instead of Google Flow, or to remake there the clips Flow refused. Cadence
does nothing on Grok unless you choose it, and Chrome asks your permission for grok.com the first
time. Cadence then works inside a Grok Imagine tab, in your own Grok account:

- It **types the prompts** for your pictures and shots into Grok's prompt box, **sets the options**
  (picture or video, resolution, length, aspect ratio) and presses the button to make them.
- It **uploads the pictures a prompt is made from**: your character, place and prop pictures, and a
  shot's opening still.
- It **adds your characters to Grok as References**: each one's picture, name and description, with
  one of Grok's own voices. They stay in your Grok account until you delete them there.
- It **reads the Grok Imagine page and asks Grok for your account's list of References and your most
  recent Imagine conversations** (their ids and times), so it doesn't add a character twice and can
  find the result of the prompt it just sent. It then reads that one conversation for the finished
  file or Grok's error. None of this is sent to us.
- It **downloads the finished pictures and clips** from Grok to your computer.

When you play a sample of a Grok voice in the panel, the sample is loaded from xAI's server
(app-media.x.ai). What you send to Grok is handled by xAI under its own terms and privacy policy,
exactly as if you had typed or uploaded it yourself.

## Downloads

Finished images and videos are saved to your Downloads folder through Chrome's downloader. Those
made in Flow come from Google's servers, with your existing Google session — the same request Flow makes when you
press its own download button. When Cadence asks Flow for an upscaled version, Flow starts the
download and Cadence gives the file its ordered name. Cadence only renames downloads that come
from Flow while it is waiting for one; your other downloads are left untouched.

To avoid making or saving the same file twice, Cadence looks up its own files in Chrome's list
of downloads: the files in the run's folder, by name, and whether each finished download is
still on disk. It doesn't read the contents of those files or look at any other download. When
you press **Show in folder** after a Studio export, Chrome opens that file's folder.

During a run Cadence keeps your computer from sleeping and stops Chrome from unloading the Flow
tab. If you turn on "Zoom Flow out during runs" (off by default), or the Flow window is too
narrow for Flow's full layout, it also zooms that one tab out so Flow keeps every result loaded.
All of these are undone when the run ends.

## Contact us

When you send an issue or a suggestion from the panel, Cadence's server emails it to the
developer through **Resend** (resend.com), with your account's email as the reply address. It
includes the message, any files you attach, and, only if you tick the box on an issue report,
details to help fix it: your settings, the open project, the activity log and the versions.
The message itself (not the attachments or details) is also kept with your account, with when
it was sent, so nothing is lost if the email fails and so the number of messages a day can be
limited.

## Reports that help keep Cadence working

**When Google Flow changes.** Cadence relies on parts of Flow's page (the prompt box, the
Generate button, the settings button, the add-image button, and Flow's menus). If it can't find
one of them, or a run keeps failing at the same step, the panel shows a warning and, while you
are signed in, sends Cadence's account service a short report: which part was missing, a
one-line description of the failure, and the Cadence version. At most one report per problem a
day. It holds no account id, no prompts, images, file names or Flow project addresses.

**Usage counts and run reports, on unless you switch them off.** Cadence shares anonymous counts
of the steps you reach and the features you use: installed, signed in, checkout opened, Gemini
key added, review request shown, review page opened, invite redeemed, free trial page seen and "Don't have a card?" pressed are each sent once; each
feature (a project type made, run or exported, a Studio feature in an exported video, and the
like) is sent at most once a day. Each is sent as just the step's name, the Cadence version, your
approximate country (from the time-zone setting, as above) and a random id made once for this
installation (not your account or device id, and never linked to your account), so Cadence can
count how many installations use a feature each day. Each finished run also sends
a short run report: the same random installation id,
the version and country, what kind of run it was, how it ended, whether it used Flow's Agent, and
how many images it made and how many Flow flagged as unusual. No prompts, media or file names.
Each voice over made in Cadence is counted the same way: that it was made, and whether it was
downloaded or turned into a video, with the same random installation id, a random id for that
voice over, the voice service's model, whether voice credits or your own key paid for it, its
length to the nearest 10 seconds, whether you had Pro, the kind of project, the day, the version
and the country. Never the script, the voice, the audio or your account.
Switch "Share anonymous usage counts" off at any time at the bottom of the Settings tab; nothing
further of any of these is sent. The days on which your account used AI movie automator (above) are
kept separately, with your account, and don't depend on this switch.

**How you heard about Cadence, only if you answer.** The first time the side panel opens after
installing, it asks how you heard about Cadence. If you pick an answer and press Send, Cadence
sends that answer, anything you type in the optional box beside it (up to 120 characters), the
Cadence version and your approximate country. No account id or install id. Skip sends nothing,
and the question is not asked again.

## What is never collected

Apart from what this policy describes, nothing is sent to us. There are no other analytics, no
crash reporting, no advertising, and no third-party libraries that phone home. No passwords, and
no card or payment details. No location beyond the country above (no GPS or city, and the IP
addresses in the sign-in service's logs aren't used to locate you). No browsing history. The
extension reads no website other than Google Flow, except the pages you send it to: Grok Imagine if
you choose to make a movie there, an AI chat's reply, and the Google Images tab it opens for you. It contains no remotely loaded code. Text that
comes back from Cadence's server or from an AI (prompts, plans, scripts) is read as text and never
run as code.

Nothing is sold or rented. Data is shared only to provide the features you use, as described
above: your account id and email with Lemon Squeezy when you upgrade (or your email with Paystack
if you pay in naira); the plan prompt with Google
if you use Gemini on your own key; Text to video scripts and prompts to reword with Google's
Gemini API; recordings to transcribe with Groq; an AI movie's prompts, pictures and characters with xAI if
you make it on Grok; stock searches with Pexels; archive searches with
Wikimedia Commons; messages you send us with Resend; and prompts and files you send to an AI chat
with that chat's company. Nothing is used for any purpose other than running your Flow and Grok batches,
building your videos, your account and your Pro subscription.

## Retention

Everything Cadence keeps locally stays on your device until you clear it (the Queue, Character and Activity
tabs each have a clear or remove control) or uninstall the extension. Files it downloads are
yours and stay in your Downloads folder. The sign-in record is kept while you use Cadence with
an account; email nwodochristian@gmail.com to have it deleted. The daily usage counts (voice over
seconds and requests, transcription seconds and trial recordings, reworded prompts, stock
searches), the days you used AI movie automator, invite rewards and your Contact us messages are
kept with that record and deleted with it. The sign-in service keeps its logs for a limited time under Supabase's own retention. The list
of suspended email addresses is kept until a suspension is lifted. Lemon Squeezy keeps its own
records of any purchase for as long as the law requires it to.

## Changes

If the extension's data handling changes, this policy changes with it before the new version
ships.

## Contact

Questions about this policy: nwodochristian@gmail.com
