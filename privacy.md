---
title: Privacy policy
permalink: /privacy
---

# Hear & Hold privacy policy

Effective date: December 28, 2026

Hear & Hold is a podcast app for iPhone. This page says what the app does with your information.
The short version: you need no account, and without one the developer receives nothing. Your library
stays on your iPhone and in your own iCloud. There is no analytics, no tracking and no advertising.

A few people were given an account on a private Hear & Hold server. The last part of this page is for
them. If you are not one of them, it does not apply to you.

## What stays on your iPhone

Unless you use iCloud sync or sign in to a server, these are kept on your iPhone only:

- your subscriptions, Inbox, Queue, playlists and downloaded episodes
- your listening position and history
- your snips, their transcript text and any notes written for them
- transcripts the app makes on the phone
- your settings, your Kids Mode PIN (in the iOS Keychain), and any AI provider key you enter (in the
  iOS Keychain)
- a record of your AI use, so the app can show your spending and cap
- the date the app asked Apple for your age range, if it had to (see "Your age range" below)
- performance reports that iOS produces for the app. They are stored on your iPhone and contain
  measurements and app states, not episode titles, transcripts or feed addresses. They leave your
  iPhone only if you share them yourself in Settings › Diagnostics.

What you export is yours to place. Export Notes to a Folder writes your snips and notes into the
folder you pick in Files; if that folder belongs to a cloud service, that service stores them. A note
holds the show's feed address and the episode's audio address, except when the app can tell that the
address is private: it has a sign-in or a key in it, or it comes from a known paid-show service.

If you have not signed in to a Hear & Hold server, the developer cannot see any of it.

## What goes to Apple

- **iCloud sync.** The app can keep your library in sync between your own devices with iCloud
  (the CloudKit private database). The data is stored in your iCloud account and counts against your
  iCloud storage. The developer cannot read it. If iCloud is off or full, the app works on this iPhone
  alone and tells you so.
- **Apple Intelligence.** When Apple Intelligence writes your snip notes, Apple's model runs on your
  iPhone. Nothing goes to the developer.
- **Podcast search.** When you search for a show, the app sends your search words to Apple's
  podcast directory (the iTunes Search service) and shows what comes back.
- **On-phone transcripts.** Apple's speech transcriber runs on your iPhone. iOS may download
  language files from Apple the first time you use a language.
- **Crash and usage reports.** If you turned on "Share With App Developers" in iOS Settings
  (Privacy & Security › Analytics & Improvements), Apple may give the developer anonymous reports
  about crashes and usage. Those come from Apple, not from the app. You can turn this off in iOS.

## Your age range

In some places, such as Texas, and California from January 1, 2027, the law has apps ask for an age range
when they are first opened. If Apple says such a law applies to you, the app asks Apple for yours: under 13, 13 to
15, 16 to 17, or 18 and older. Depending on where you live, Apple asks you first or answers by itself. The
app never learns your birthday. It doesn't keep the answer or send it to anyone: it keeps only the date it
asked, on your iPhone and outside your backups, so that it asks again only after a year. The app works the
same for every age range. Settings › Delete All Data removes the date. You manage your age range in iOS
Settings › your name › Personal Information › Age Range for Apps.

## What goes to the AI provider you choose

Apple Intelligence is the default. You can instead enter your own API key for Claude (Anthropic),
OpenAI or Gemini (Google). This is optional.

- The key is stored in your iPhone's Keychain. With "Sync with iCloud Keychain" on, which it is
  unless you turn it off, Apple also keeps it in your iCloud Keychain, encrypted, for your other
  devices. The app sends the key only to that provider.
- Before the first send to a provider, the app shows what will be sent and asks you. Nothing is
  sent until you agree. You can change your answer in Settings › AI Services.
- What is sent for a request: transcript passages, the episode and show titles, your question, if
  you ask one, and your snip prompt, if you wrote one for your notes. The request carries your key,
  which tells the provider whose account it is.
- Build a Playlist sends more, because it chooses from your library: titles, authors, languages,
  descriptions, dates, lengths, episode counts, which episodes you have played or started, and your
  playlists' names and rules. It asks you on its own before the first send. It never sends audio,
  transcripts, your private notes, or the feed addresses and links in your library.
- The provider processes the request under its own terms and privacy policy, and your own account
  with it. The developer is not a party and does not see the request. The provider may keep it for
  its own period; check its policy.
- Kids Mode does not call outside AI providers.

If you never enter a key, nothing goes to an AI provider other than Apple.

## What the sites that host podcasts see

To fetch a show's feed, artwork, transcript or audio, the app makes an ordinary web request to the
site that hosts it, as any podcast app or browser would. That site can see your iPhone's IP address
and the usual details that come with any web request. Podcast hosts and
advertising networks may count downloads. The app does not control what they do with that. They
are not run by the developer. If you use a VPN or a private relay, they see that instead.

## Your own gPodder or PinePods server

If you connect a gPodder-compatible server or a PinePods server, the app talks to the server
address you enter, with the account you enter. It sends your subscriptions and listening progress
there. That server is yours or someone you chose. The developer does not run it and does not see it.

## What the app does not do

- No analytics, no crash-reporting service and no advertising SDK.
- No tracking across apps or sites, and no advertising identifier.
- Nothing is sent to the developer unless you sign in to a Hear & Hold server.
- Your data is not sold or shared with data brokers.

## Children

Hear & Hold is not a children's service, and server accounts are not made for children. Without an
account the developer collects no information from anyone, including children. Kids Mode is a PIN lock
on your own iPhone: a parent sets a PIN, and while the mode is on, adding shows and the other locked
actions need the PIN, and the app is signed out of any Hear & Hold server. The PIN stays in the
Keychain on that iPhone. Podcasts can contain material for adults. In
Kids Mode, the podcasts you have added are the approved list: a child cannot search for others or add
any on that iPhone without the PIN.

## Deleting your data

- Delete the app to remove what it stored on your iPhone, except the items in the Keychain. iOS can
  keep an app's Keychain items after the app is deleted, so before you delete it, remove your AI
  provider key (Settings › AI Services › Remove Key), sign out of PinePods and of a Hear & Hold
  server, and clear the gPodder password, if you used any of them. A Kids Mode PIN that is left
  behind does nothing: the app clears it if you install it again.
- To remove your data from iCloud, go to Settings › your name › iCloud › Manage Account Storage
  (or Storage), choose Hear & Hold, and delete its data.
- To stop an AI provider holding your requests, use that provider's own account tools. Revoke the
  API key in the provider's console if you no longer want it to work.
- Without an account the developer holds none of your data, so there is nothing to request.

## Changes to this policy

If the app starts to handle information differently, this page is updated first and the effective
date changes. The earlier versions stay in the page's history on GitHub.

## Contact

Use the [support page](https://hear-and-hold.github.io/hear-and-hold/). It links to the Issues
page, where you can ask a question or report a problem. Do not post personal details, API keys or
private feed addresses there. Security problems are reported privately, as the support page explains.

## If you sign in to a Hear & Hold server

This part is only for the few people who were given an account. The developer runs a private server
for them, and makes each account by hand. The app has no sign-up, and it contacts that server only if
you connect to it in Settings › Diagnostics. Once you have signed in, the server keeps, for your
account:

- the name and email address of the account you sign in with
- the shows you follow, your playlists, Queue and per-show settings
- what you play: positions, played and starred episodes, and your listening history
- your snips, notes and tags, and the questions you ask about episodes with their answers
- audio files you upload, and transcripts your iPhone makes

It is used to run the app's features for you: sync, the web library, transcripts, summaries, notes
and answers. It is not used for advertising or tracking, and it is not sold. The developer runs the
server and can see what is on it.

These companies process some of it for the server, under their own terms:

- Microsoft (Azure): hosts the server and handles the sign-in
- Anthropic: writes summaries, notes and answers from transcripts and your questions
- Cloudflare and Modal: turn episode audio, and audio you upload, into text, and prepare transcripts
  for search. When you ask a question, Cloudflare gets its words too, to find the passages it is about

An upload you make a share link for can be opened by anyone who has the link.

Signing out stops the app from sending anything more. What the server already has stays until you
delete snips and uploads in the app, or ask the person who gave you the account to remove it. Removing
the account deletes everything listed above that the server keeps for it, your share links included.
Transcripts and summaries of podcast episodes other people can hear too stay, without anything that
says who asked for them. Backup copies are gone within about 60 days.
