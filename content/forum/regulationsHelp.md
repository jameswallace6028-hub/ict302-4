
+++
date = '2026-12-07T11:30:45-05:00'
author = 'Devon Brooks'
draft = false
title = "Accessibility Issue: Screen reader skipping candidate bios on the sample ballot"
type = "forums"
+++


**Devon Brooks** | *Unverified User* | Today, 11:30 AM
> Hey all, I'm testing out the sample ballot feature with VoiceOver enabled on iOS. It reads the candidate names and party affiliations fine, but whenever I swipe right to read the candidate statements, focus jumps straight to the next race. Anyone know a workaround?

---

**ElenaTech** | *Community Helper* | Today, 11:48 AM
> Hey Devon, I just reproduced this on iOS! The candidate bio cards are currently collapsed inside an accordion container that VoiceOver treats as decorative text unless expanded first.
> 
> Try double-tapping directly on the **"View Candidate Statement"** label before swiping right—that forces focus into the text block. I've also flagged this for the dev team so they can fix the tab order in the next patch.

---

**SamDaMod** | *Moderator* | Today, 12:05 PM
> Thanks for catching this, Devon, and appreciate the workaround, Elena! I've logged ticket **#4082** with our accessibility engineering team to make sure candidate statements are automatically exposed to screen readers without needing an extra tap.

---

**Devon Brooks** | *Unverified User* | Today, 12:14 PM
> *Replying to @ElenaTech:*
> 
> Double-tapping the label worked! Appreciate the quick help and glad to hear it's getting patched before election week.