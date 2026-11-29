---
name: roblox-video-ideas
description: רעיונות לסרטוני רובלוקס (Roblox) ברמה של סרטונים ויראליים. Use whenever the user wants Roblox video ideas, scripts, hooks or titles, asks why Roblox videos stall, or makes a Roblox / Roblox Studio video for TikTok, YouTube Shorts or Reels. Researches what is winning right now, filters the outlier Roblox videos, breaks down the thinking behind their ideas, and generates scored, ready-to-film ideas built for Roblox Studio. Also enforces the user's rule: Roblox Studio videos are marked NOT AI.
---

# Roblox video ideas

Goal: give the user Roblox video ideas that can break past their usual view ceiling
(around 30K on past videos). Base them on what is winning right now, not on generic tips.

Reply in the user's language (usually Hebrew). Keep the output short and ready to film.

## Rule that always applies: AI label

The user makes these videos in **Roblox Studio**. Every idea, script, caption or upload
checklist for a Roblox video must say **AI label: OFF (Not AI, made in Roblox Studio)**.
If you add AI-generated parts yourself (AI voiceover, AI images or AI footage), tell the user
that those parts may need disclosure on the platform. Never hide that.

## Step 1: Context (fast)

1. Read memory for the channel profile and results log (`roblox-video-results`,
   `roblox-channel-profile`) if they exist.
2. If you don't know them yet, ask once, in one message:
   platform(s), channel format (Studio story/animation, gameplay, meme, devlog),
   typical views, and links or screenshots of their 2–3 best videos.
   Don't block on it. If they don't answer, carry on and say what you assumed.

## Step 2: Find what is winning now (fresh every time)

Trends here move in days, so never rely only on memory or on this file. Run these
searches in parallel (WebSearch, mode `standard`; use `extended` only if results are thin):

- `most played Roblox games <current month year>` (trackers: rostats.io, trendoday.com, geeiq.com)
- `fastest growing new Roblox games <month year>`
- `viral Roblox meme TikTok <month year>` and `Roblox Shorts trend <month year>`
- `<top 3 games from the charts> viral video` / `<game> meme`

Many sites are blocked to direct fetch in cloud sessions. If WebFetch fails, work from the
search summaries and ask the user to paste links or screenshots of outlier videos they see.
Those are the best data you can get.

### Filtering for real outliers

A video counts as a "winner" worth studying only if it is:
- **Recent**: posted in the last ~30 days (older ones only show evergreen patterns).
- **An outlier**: at least 3–5× the views of that channel's typical video. A small channel
  that pops proves the *idea* worked. A huge channel's normal video proves only that it's famous.
- **Reproducible in Roblox Studio** by one creator.

Collect 5–10 winners. If you can't verify numbers, say so and label them "reported".

## Step 3: Break down the idea, not the video

For each winner, fill in this "idea DNA" (one line each):

| Field | Question |
|---|---|
| Core promise | What does the viewer expect to see, in one sentence? |
| Curiosity gap | What question keeps them watching to the end? |
| Emotion | Laugh, shock, fear, nostalgia, revenge, satisfaction, outrage? |
| Cold-viewer test | Would someone who doesn't play this game get it in 2 seconds? |
| Share trigger | Why would someone send it to a friend? |
| Trend fuel | Which current game, meme, sound or news does it ride? |
| Structure | Hook → escalation → payoff → loop? Length? |

Then find the pattern shared by 2–3 winners. That pattern is the lesson, not any single video.
Match it to the library in `references/idea-patterns.md` and add any new pattern you find there.

## Step 4: Generate ideas

Combine **a proven pattern** + **a current trend** + **a Roblox Studio advantage**.
Studio's advantage: the user controls the map, camera, characters and physics, so they can
show scenarios that are impossible in normal gameplay. Lean on that.

Do not copy other creators' videos, titles or footage. Take the thinking, not the content.
Platforms push down unoriginal content, and copying is unfair to the creator.

Generate about 15 raw ideas internally, score them, and show the user only the best 5–7.

### Scoring (0–2 each, max 12; show only ideas scoring 9+)

1. **Cold hook**: is the first 1–2 seconds clear and gripping to a stranger?
   This is what breaks a ~30K ceiling.
2. **Retention**: is there a reason to stay to the end (escalation, countdown, reveal)?
3. **Share trigger**: would someone send it to a specific person?
4. **Trend timing**: does it ride something hot *this week*?
5. **Feasible in Studio**: can one person build and film it in a day or two?
6. **Originality**: is it clearly the user's own take?

## Step 5: Output format (per idea)

```
### <number>. <working title>
Pattern: <pattern name> | Trend: <game/meme> | Score: <x>/12
Hook (0–2s): <what's on screen + on-screen text>
Beats: 1) ... 2) ... 3) ... payoff: ...
Length: <seconds> | Ending: <loop / cliffhanger / question to comments>
Build in Studio: <map/assets/camera notes, 1–2 lines>
Caption + 3–5 hashtags: ...
AI label: OFF (Not AI, made in Roblox Studio)
Why it can pass 30K: <one line tied to cold hook / retention / shares>
```

End with: which idea to film first, and why.

## Step 6: Learning loop

When the user reports results (views, average watch time, % viewed to end, shares, % non-followers),
add a line to the memory note `roblox-video-results`:
`<date> | <title> | <pattern> | <trend> | views | avg watch % | shares | note`.
Before generating new ideas, read it. Push patterns that beat the user's median,
and drop the ones that keep stalling. Say in one line which past result changed your picks.

## Honesty rules

- Never promise views. Say "has a better chance because…".
- Label unverified numbers from blogs as unverified.
- No misleading clickbait: if the payoff doesn't match the hook, retention drops and reach drops with it.
- Many Roblox viewers are kids. Remind the user to set the platform's audience setting
  ("made for kids" on YouTube) honestly, and keep ideas suitable for the audience.
