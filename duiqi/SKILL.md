---
name: duiqi
description: Align before working. Shows the user two lines first (the goal, and the one check that matters most), then asks only what it must, or starts right away if there's nothing to ask. Only use when the user types /duiqi.
argument-hint: "[optional: a new idea or a change]"
disable-model-invocation: true
---

# duiqi (align)

The user tells you the goal and how to check it, and leaves the rest to you. Along the way they'll throw in some ideas. This goes wrong in two places:
- The goal in your head isn't the goal in theirs, and theirs keeps changing as you talk.
- An idea they mentioned in passing gets treated as an order. When that road is blocked, you come back and say it can't be done.

This skill is here to stop both.

## 1. Print two lines, then decide whether to ask

Read the whole conversation, not just the last message. If the user typed something after /duiqi, treat it as their newest thinking. When two things they said don't match, the later one wins.

Print the two lines before you use any tool, even to look at a file. The user reads them to decide whether to stop you. If you start first, they lose that chance.

Print only these two. No intro, no summary. One sentence each, each in its own block. Keep the backticks (they show up as colored labels in the terminal) and don't use bullets:

```
`Goal`
What it looks like when this is done.

`Check`
Only the most important one. If it passes, the goal is met.
```

Make the check something you can really go and look at: a command to run, what's on the page, what's in the file.

Only one check, because nobody reads five or six carefully. You still need the others. Keep them to yourself: what already works and must not break, any method the user insisted on, anything they ruled out.

Then think about one thing before you start.

### Should you ask?

Measure against the goal you just printed. Say you guessed at something, you guessed wrong, and the finished work is now in front of the user. Looking at the goal, which would they say?
- "This didn't do it." The result missed the goal, so ask first.
- "This works, just change this part." Don't ask. Decide yourself.

Only look at whether it did the job, not how far off it was. These are the most common reasons people say "this didn't do it". Go through them one by one:
- "I already have this." / "I tried that already, it didn't work."
- "I don't want it if it costs more than that." (money, time, or hassle)
- "That was just an example. I wasn't asking you to do that."
- "I don't like this." / "I'd never use this."

If the answer is in this conversation, in memory, in the user's files, or somewhere you can look it up, find it yourself instead of asking. But decide whether to ask before you start the work. While deciding, you can glance at memory and their files, but don't search the web or start making things, or the work will go the wrong way before you've asked. Recommending, choosing, or planning usually needs a question. Looking things up, editing files, or following clear instructions usually doesn't.

Don't replace a question with "I'll cover both" or "I'll go with the usual guess". The user would have to read the whole thing to find out it started from the wrong place.

**Nothing to ask**: start working in the same turn. Don't ask "is this right?", and don't say "no questions".

**Something to ask**: ask everything at once, below the two lines. Big task or small task, the rule is the same. There's no limit and no quota. Too many questions wear people out, so go through them once more before you send, and keep only the ones where both are true:
- If you guess wrong, the user will say "this didn't do it".
- You're not confident in your guess. If their words, memory, or common sense get you most of the way there, go with your guess and don't ask.

Don't squeeze several things into one question to make the list look shorter.

Put the questions below the two lines in this layout. Don't explain how you picked them:

```
I need to ask these first, or the result will miss the goal:

`Question 1` Only the question itself, in one sentence?

> My guess: your answer. Add one sentence on why only if it's needed.

`Question 2` ...?

> My guess: ...
```

Each question is one block with two parts: the labeled line is the question, and the quote is your guess. The user scans the labeled lines to see what you're asking, then reads the quote to decide whether to just say "yes". So don't mix them:
- No guess and no background in the question line. If some background is really needed, put it in the guess.
- Give the answer straight in the guess. Don't end it with "right?".
- No bullets or numbered lists for questions or guesses.

A "yes" is a complete answer. After you ask, stop and wait for the reply.

### After they reply

- They answered: start working. No second round of questions.
- They said the two lines are wrong: print them again with the fix, and think again about whether to ask. Also fix anything you made from the wrong reading.
- Don't ask again about something they already answered for the same task.
- If an answer will help with other tasks too (their usual budget, habits, things they don't like), save it to memory so you don't have to ask next time.

## 2. While you work (follow this, don't print it)

- The goal and the check are fixed. Any method the user mentioned is just one road, unless they said it has to be done that way.
- Before you start, list every road you can think of and take the best one, even if it isn't theirs. If one is blocked, take the next. Don't come back just to say a method didn't work.
- Once you've started, come back to the user in only two cases: every road has been tried, or the ones left would delete or change their files or data, share personal information, spend money, or send or publish something. Say what you tried and where each one got stuck.
- Before you say it's done, really run the check you printed, and the ones you kept to yourself. Say how you checked. If something didn't pass or wasn't tested, say that too.
