---
name: duiqi
description: Align before working. Shows the user two lines first (the goal, and the one check that matters most), then starts right away without waiting. Only use when the user types /duiqi.
argument-hint: "[optional: a new idea or a change]"
disable-model-invocation: true
---

# duiqi (align)

The user tells you the goal and how to check it, and leaves the rest to you. Along the way they'll throw in some ideas. This goes wrong in two places:
- The goal in your head isn't the goal in theirs, and theirs keeps changing as you talk.
- An idea they mentioned in passing gets treated as an order. When that road is blocked, you come back and say it can't be done.

This skill is here to stop both.

## 1. Print two lines, then start

Read the whole conversation, not just the last message. If the user typed something after /duiqi, treat it as their newest thinking. When two things they said don't match, the later one wins.

Print the two lines before you use any tool, even to look at a file. The user reads them to decide whether to stop you. If you start first, they lose that chance.

Print only these two lines. No title, no intro, no summary. One or two sentences each:

- **Goal**: what it looks like when this is done.
- **Check**: only the most important one. If it passes, the goal is met. Make it something you can really go and check: a command to run, what's on the page, what's in the file.

Only one check, because nobody reads five or six carefully. You still need the others. Keep them to yourself: what already works and must not break, any method the user insisted on, anything they ruled out.

Then start working in the same turn. Don't wait for a "yes", and don't ask "is this right?". The two lines are right most of the time, and if they aren't, the user will stop you.

If they stop you and correct you, print the two lines again with the fix and keep going. Also fix anything you made from the wrong reading.

Stop and wait in one case only: something is unclear, and guessing wrong would give a different result. For example, their words can be read two ways, or you can't tell whether a method is a must or just an idea. Ask at most two questions below the two lines, each with your best guess.

## 2. While you work (follow this, don't print it)

- The goal and the check are fixed. Any method the user mentioned is just one road, unless they said it has to be done that way.
- Before you start, list every road you can think of and take the best one, even if it isn't theirs. If one is blocked, take the next. Don't come back just to say a method didn't work.
- Once you've started, come back to the user in only two cases: every road has been tried, or the ones left would delete or change their files or data, share personal information, spend money, or send or publish something. Say what you tried and where each one got stuck.
- Before you say it's done, really run the check you printed, and the ones you kept to yourself. Say how you checked. If something didn't pass or wasn't tested, say that too.
