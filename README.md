# /duiqi

A Claude Code skill that makes AI tell you, in two lines, what it thinks your goal is and how to check it. If it has to ask you something first, it asks. If not, it starts working. "Duiqi" (对齐) is Chinese for "align".

![Goal and check, in two lines](images/two-lines.png)

## Why I made it

Telling AI how to do every step is like a grade schooler bossing a college student around. Agents are really good now, and if you keep doing that, you never see what they can do.

I think what matters now is being clear on two things: the goal, and how to check it's done. Then let it work. But how do you know you were clear? That's what this skill is for.

## What it does

- **Two lines first.** The goal, and the one check that matters most. If it got you wrong, you see it right away.
- **It asks only when it has to.** That's when a wrong guess would miss your goal and it isn't sure of its guess. Every question comes with its guess right below, so you can just say "yes".
- **Nothing to ask? It starts.** It doesn't wait for your OK. If something looks wrong, you stop it.
- **Your ideas are options, not orders.** If there's a better way, it uses that. If one fails, it tries the next.
- **It comes back before anything risky.** Deleting or changing your files, sharing personal information, spending money, sending or publishing.
- **It really runs the check** before it says "done".

## Install

```bash
git clone https://github.com/Eriq7/claude-code-duiqi.git
mkdir -p ~/.claude/skills
cp -R claude-code-duiqi/duiqi ~/.claude/skills/
```

## Use

Type `/duiqi` and what you want. Your goal keeps changing while you work, so when it changes, run it again.

It works in every project, and only runs when you type it (it's set with `disable-model-invocation: true`).

## 中文版

中文版在 [zh/duiqi/](zh/duiqi/)，安装方法一样，换成复制这个文件夹就行。
