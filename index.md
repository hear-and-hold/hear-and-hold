---
title: Support
permalink: /
---

# Hear & Hold support

Hear & Hold is a podcast player for iPhone. It plays the shows you follow, and it lets you save a
moment with one tap (a snip) and read it later as text, with a title, a summary and key points.
Your library stays on your iPhone and in your own iCloud. You do not need an account.

This page says how to get help. Help is given as time allows, with no promised reply time.

## Get help

1. **Search first.** Your question may already have an answer in the
   [existing issues](https://github.com/hear-and-hold/hear-and-hold/issues).
2. **Report a problem or ask a question.** Open a new issue and pick the form:
   - [Report a problem](https://github.com/hear-and-hold/hear-and-hold/issues/new?template=bug.yml)
   - [Ask a question](https://github.com/hear-and-hold/hear-and-hold/issues/new?template=question.yml)

You need a free GitHub account to open an issue. Issues are public.

## What not to paste

Issues are public, so never put these in one:

- API keys or tokens for Claude, OpenAI, Gemini or any other service
- private feed addresses (feeds with a secret in the link, such as a Patreon or paid-show feed)
- personal details: your name, email, phone number, address or Apple ID
- screenshots that show any of the above

If you pasted a key by mistake, revoke it in the provider's console right away. Editing the issue
does not remove it from the page history.

## Report a security problem privately

Do not open a public issue for a security problem. Use "Report a vulnerability" on the repository's
Security tab (GitHub's private vulnerability reporting). See SECURITY.md in the repository.

## Questions and answers

**Which AI options are there, and what do they cost?**
Apple Intelligence is the default. It is free, and it runs on your iPhone. You can instead enter
your own API key for Claude (Anthropic), OpenAI or Gemini (Google) in Settings › AI Services. Then
you pay that provider directly, at its prices. The app shows an estimate before a long run, and you
can set a monthly cap and see a running total. The app asks before it sends anything to a provider
the first time. The developer is not paid and receives nothing.
With no AI at all, everything else works, and a snip still shows its words from the transcript.

**Which iPhones have Apple Intelligence?**
Apple Intelligence needs an iPhone that supports it, such as iPhone 15 Pro or later, with it turned
on in iOS Settings, in a language and region Apple supports. Check Apple's own list for your model.
On other iPhones, use your own key or no AI.

**Where do transcripts come from?**
Your iPhone makes them, with Apple's transcriber, while the app is open or playing. To get one, tap
Generate Transcript in the player's menu or in the menu of a downloaded episode. When you save a snip
in an episode that has no transcript yet, the app makes one by itself, and the snip then shows its
words and gets its note. The app downloads the episode for this. It waits for Wi-Fi, unless you turned
off Wi-Fi Only for Automatic Downloads in Settings › Downloads.

**How does iCloud sync work?**
The app keeps your library in your own iCloud (the CloudKit private database) so your iPhones
and iPads that use the same Apple Account share it. It uses your iCloud storage. If iCloud is off,
signed out or full, the app works on this iPhone only and says so. The developer cannot see your
iCloud data. Make sure iCloud is on for Hear & Hold in Settings › your name › iCloud.

**Can I import my subscriptions from another podcast app?**
Yes. Export an OPML file from your old app, then import it when the app first opens, or later in
Settings › Import & Export.

**Can I take my snips and notes somewhere else?**
Yes. Settings › Import & Export › Export Notes to a Folder writes one Markdown file per episode into
a folder you pick, for Obsidian or any app that reads Markdown. Export again whenever you like: only
what changed is written, and what you add below the last line of a note stays. An episode has a file
when you saved a snip in it, or when you played it and it has a summary.

**What is Kids Mode?**
A PIN lock on your own iPhone. A parent adds the shows, then turns Kids Mode on. While it is on,
the shows already added are the approved list: a child cannot search for others or add any without
the PIN. It is not a children's service: there are no accounts, and a show you add can include adult
content. Reinstalling the app clears the PIN. iOS Screen Time can stop the app from being deleted.

**What is "Connect a Hear & Hold Server" in Settings › Diagnostics? Can I get an account?**
It is for a few people who were given an account on a private server. There is no sign-up, and
accounts are not offered or sold. You do not need one: everything on this page works without it, and
your data stays on your iPhone and in your iCloud.

## About this page

What the app does with your information is in the
[privacy policy](https://hear-and-hold.github.io/hear-and-hold/privacy).
