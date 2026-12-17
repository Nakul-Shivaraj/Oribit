# Orbit: A Visual Friendship Tracker

![Orbit: you as the sun, friends as planets on four rings](orbit-thumbnail.png)

**Live app:** https://claude.ai/artifact/WcabsLbzKo2hdhrWqPZAor

Orbit shows you who you're losing touch with. You are the sun in the middle, and each friend is a planet. The longer you go without talking, the farther they drift. Log a call, text or coffee and the planet glides back toward you.

Built by **Nakul Shivaraj** for CS 6983 AI Coding (Project 1) at Northeastern University.

## The problem

Friendships fade quietly. In Mom Test interviews, people said they get busy, lose track of time zones (two missed a call or a birthday because of one), forget promised follow-ups, and don't know how to restart after a long gap. Orbit makes the drift visible and makes reaching out easy.

## How drift works

Each person has a catch-up goal, like every 2 weeks. Orbit divides the days since you last talked by that goal and places them on a ring:

| Ring | When |
|---|---|
| 🟢 On track | under 75% of the goal |
| 🟡 Due soon | 75% to 100% |
| 🔴 Overdue | up to 2x the goal |
| 🟣 Drifting | more than 2x |

## Features

- **Orbit view:** see everyone at a glance, with photos as planets
- **Log in 2 taps:** call, text, video, coffee or hang out, with an optional note
- **Edit or delete** any logged catch-up
- **Birthdays:** the planet glows 🎂 for 7 days before
- **Talking points:** save topics for next time and check them off
- **Follow up by:** a date and note, a 📌 on the planet, and Mark done
- **Their time:** a friend's local time, with a "Late night there" heads-up
- **Message ideas:** Claude writes 3 opener texts (casual, warm, follow-up)
- **Reach out next:** a list of who needs attention first
- **Also:** group filter, search, look-ahead preview, list view, and an Animations on/off switch
- Works on **phone and desktop**, and data is **saved in your browser**

## Try it

1. Open the [live app](https://claude.ai/artifact/WcabsLbzKo2hdhrWqPZAor).
2. Tap **Try sample people** to load a demo orbit.
3. Tap a planet, then tap **Call**, and watch it glide toward the sun.
4. If nothing moves, tap **Animations off** to turn them on. This happens when your computer is set to reduce motion.

Message ideas only work from the claude.ai link, because they use Claude. Everything else also works when you open `orbit.html` on its own.

## User stories

| # | As a… | I want to… | So that… |
|---|---|---|---|
| 1 | busy grad student | see at a glance who I haven't talked to in a while | people don't drift away without me noticing |
| 2 | someone with little free time | log a call or message in a few taps | keeping my orbit current doesn't feel like a chore |
| 3 | someone who forgets dates | see upcoming birthdays on my orbit | I don't miss a call that matters |
| 4 | someone who blanks on calls | save things to tell a person next time | I remember them when we talk |
| 5 | someone who meets many people at events | note where we met and what we talked about | I can pick up where we left off |
| 6 | job seeker | set a follow-up date for a contact | I don't lose an opportunity by forgetting |
| 7 | international student | see a friend's local time | I call at the right moment |
| 8 | friend | add a photo from when we met | I remember the person better |

All 8 pass.

## Tech

- React 18 (with [htm](https://github.com/developit/htm) instead of JSX, so it runs as one file with no build step)
- Built and hosted as a Claude artifact
- Data saved in the browser with `localStorage`
- Message ideas call Claude through the artifact's built-in Claude access
- Responsive layout for phone and desktop

## How it was built

Built with Claude, one feature at a time: a first version from a plan, a check against the rubric, then new features in small steps. A real bug, where the glide didn't show, turned out to be the computer's reduce-motion setting, and was fixed with an in-app switch. The last features came straight from Mom Test interviews.

Testing: 178 automated code tests and 124 checks in a real browser, with no console errors.

## Files

- `orbit.html`: the full app in one file
- `orbit-thumbnail.png`: the project thumbnail
- `orbit-slides.pptx`: the presentation

## License

MIT. See [LICENSE](LICENSE).
