#!/bin/env slides

# Adversarial Interoperability

*By Bruce Hill*

(But ideas plagiarized from Cory Doctorow)

-----------------------------------

# Interoperability

Outlets are designed to **interoperate** with appliances.

|Outlet             |Plug           |
|-------------------|---------------|
|![](nema-5-15.png) | ![](plug.jpg) |

Any appliance can interoperate with any outlet.

-----------------------------------

# Proprietary Lock-in

Some companies don't want you to interoperate.

![](hp-ink.webp)

HP sells printer ink for $34,000 per gallon.

HP printers are designed to reject ink from other manufacturers.

-----------------------------------

# Adversarial Interoperability

Adversarial Interoperability is when
you make two things interoperate
when someone doesn't want you to.

![](lego.jpg)

<!--pause-->

Mega Bloks (top)
Lego (bottom)
(many lawsuits)

<!--pause-->

![](3d-printed-lego.jpg)

Lego: 😱

-----------------------------------

# No Crimes Please

This talk is not about doing crimes!

![](thief.jpg)

I am not a lawyer!
Some forms of adversarial interoperability are legal, some aren't.
Don't trust me if I say something is legal!
<!--pause-->

-----------------------------------

# CFAA

That said, these are some things that are probably **illegal**...

You can go to prison if you:

> accessed a computer without authorization or exceeding
> authorized access

- The Computer Fraud and Abuse Act (1986 US Law)

![](hackers.jpg)

**Don't access a computer without authorization!**

-----------------------------------

# DMCA

Also, the Digital Millenium Copyright Act says:

> No person shall circumvent a technological measure that
> effectively controls access to a work

**Don't circumvent copyright protections!**

(...except in some circumstances...)

-----------------------------------

# No Tools Either

DMCA also says:

> No person shall manufacture, import, offer to the public,
  provide, or otherwise traffic in any technology, product,
  service, device, component, or part thereof, that is
  primarily designed or produced for the purpose of
  circumventing a technological measure that effectively
  controls access to a work protected under this title;

**Don't make/distribute tools to circumvent copyright protections!**

-----------------------------------

# Laws Are Mutable

These are the current laws on the books in the US.

These laws suck and criminalize lots of behavior
that is legitimately in the public interest.

Laws can be changed because we (currently) live
in a constitutional democracy!

Write to your senator and donate to the EFF!

But for this talk, I will focus on **currently legal** things.

-----------------------------------

# Pop Quiz

What do these people have in common?

![](billionaires.jpg)

<!--pause-->
- Can't differentiate computers and furniture
<!--pause-->
- Billionaires
<!--pause-->
- Exploited workers and circumvented antitrust laws (redundant)
<!--pause-->
- Correct answer: **Adversarial Interoperators**

-----------------------------------

# Case Study 1: Excel

What is this?

![](lotus-1-2-3.png)

Microsoft Excel,
everyone's favorite spreadsheet program, right?

<!--pause-->

**WRONG:** This is Lotus 1-2-3

-----------------------------------

# Microsoft 1987

![](gates-1987.jpg)

- Bill Gates was selling MS-DOS
- Getting their asses kicked by Lotus 1-2-3
- Created a clone of Lotus 1-2-3 called "Excel"
- Made Excel **interoperaable** with Lotus 1-2-3 files

**Adversarial interoperability**

-----------------------------------

# Result

Did Bill Gates go to jail?

![](gates-mugshot.jpg)

<!--pause-->

No. He became a billionaire.

![](gates-billionaire.jpg)

-----------------------------------

# Jobs and Work

*Steve Jobs letting the computer use **him** as furniture for a change.*

![](steve-jobs.jpg)

<!--pause-->

Apple pulled a Microsoft on Microsoft and
made a spreadsheet program that reads Excel files

![](iwork.jpg)

-----------------------------------

# Google Sheets

Then Google pulled a Microsoft on Microsoft and Apple

![](sheets.png)

-----------------------------------

# Adversarial Interoperability

All of these spreadsheet programs succeeded because 
they took the dominant proprietary file format
and **interoperated** with it.

Lotus did not want Microsoft to use its file format

Microsoft did not want Apple or Google to use its format

-----------------------------------

# The Lesson

All of these entrepreneurs (derogatory) took on an **incumbent**
and used **interoperability** to steal their market share.

This let new market entrants disrupt the dominant players.

Instead of a monopoly in spreadsheet software, we have
**competition**

<!--pause-->

![](open-office.png)

Heck, you can even use Open Office!

-----------------------------------

# Logical Conclusion

What does that mean?

<!--pause-->

![](incumbent-season.jpg)

**Adversarial Interoperability is fair game!**

-----------------------------------

# Practical Terms

Many incumbents suck!

But we're often stuck with them:

- Microsoft Outlook
- Facebook
- The App Store
- Google Play
- Your smart TV
- Reddit
- GitHub
- Slack
- Discord
- Zoom

-----------------------------------

# Why Are we Stuck?

We can't leave them because:

- They have our data
- Our friends and family won't leave
- Our employers force us to use them
- They have a monopoly and bought all their competitors
- The alternatives suck
- In other words: **Switching costs are too high**

*All of these can be overcome!*

-----------------------------------

# The Playbook

I'm going to give you a playbook for
how to stick it to these incumbents and
liberate yourself from their walled gardens
using adversarial interoperability

-----------------------------------

# Technique 1: APIs

Many of these companies have **public APIs**

You can just get an API key and write a program
that interoperates with their software.

Examples:

- Slack
- Discord
- Bluesky
- YouTube

You can use this software *without using this software!*

-----------------------------------

# Example: Hackney

Hackney is a mobile app that you give your
uber/lyft/waymo/etc. credentials (local only!)
and it logs in as you and makes API requests on your behalf.

![](hackney.jpg)

This lets you compare prices across apps and get a
view that doesn't cram a bunch of ads and upsells
into your face.

-----------------------------------

# Technique 2: Bridges

A bridge is a piece of software that bridges the gap
between one piece of software and another:

- A tool that automatically cross-posts from one platform to another
- A tool that lets you use an alternative frontend
- A tool that mirrors your code to alternative hosts

-----------------------------------

# Example: Trillian

![](trillian.jpg)

Trillian let you log chat with people on multiple
instant messaging platforms:

- AIM
- Yahoo
- MSN
- ICQ
- Facebook
- Twitter
- LinkedIn
- FourSquare
- Etc.

You give it your login, it pretends to be you.

-----------------------------------

# Technique 3: Data Export

You can also take your data and leave.

![](data.jpg)

Because of Europe's GDPR and California's CCPA:

- If you live in those jurisdictions, you have a
  **legal right** to export your data.
- Companies had to build a feature to let you export your data
- It is hard to establish legal residence
- Noncompliance is more costly than overcompliance
- You can usually export all your data even if you don't
  live in one of the cool jurisdictions

-----------------------------------

# Facebook Export Example

![](facebook-export-1.jpg)
![](facebook-export-2.jpg)

-----------------------------------

# Slack Export Example

![](slack-export.jpg)

-----------------------------------

# Technique 4: Reverse Engineering

- A lot of companies rely on **obfuscation** for security
- Reverse engineering is the process of unwinding obfuscation
- If you have a proprietary tool that can handle your data
- And you have your data
- You can work out your own way to work with your data

-----------------------------------

# Technique 5: LLMs

It turns out LLMs are **really** good at
adversarial interop.

- Good at reverse engineering
- Good at using APIs
- Good at making projects look professional
- Good at cloning features

-----------------------------------

# Example: Photocraft

![](photocraft.webp)

Photocraft is a feature-for-feature clone of Photoshop

Can read Adobe's PSD file format!

Someone Microsofted Adobe

-----------------------------------

# Technique 6: Scraping

![](you-wouldnt.jpg)

- You can just download and save webpages
- Surprisingly useful
- Webpages have information
- Companies *love* gathering your information
- Companies *hate* when you gather their information:
  - Algorithmic bias
  - Illegal practices
  - Pricing patterns over time
  - Disinformation
  - Documenting enshittification
  - Embarrassing things they wish you forgot

*Downloading public data for research is legal!*

-----------------------------------

# Scrape Responsibly!

- Use rate limiting
- Respect HTTP 429: Too Many Requests
- Comply with `robots.txt`

-----------------------------------

# Technique 7: Freeloading

- A lot of companies provide free or subsidized services
  - GitHub
  - Google
  - Anthropic/OpenAI
- These services can be used to host or develop
  adversarial interoperability projects
- Usable as a backend/backstop for your projects
  - Making a GitHub competitor? Mirror to GitHub for backups
  - Building a better Codex? Use Codex to write it
  - Making a search engine? Scrape Google results

-----------------------------------

# Techniques 8+

- Ad blocking
- Proxying
- Jailbreaking
- Transfer learning
- Third party repairs
- Aftermarket accessories
- Modding
- Emulating
- Much, much more!

-----------------------------------

# Go Interoperate Today

I urge all of you to consider practicing Adversarial Interop!

- The incumbents in our industry suck
- Enshittification is rampant when incumbents get too comfy
- They got to be incumbents through adversarial interop
- It's only fair play
- It's never been easier than today with LLMs
- You don't have to play nice, just play legal :)
