# 🤖 Robo Links

**A Connections-style word game for the classroom. Find the four groups and lock up Glitch the computer virus!**

Robo Links is a vocabulary game for M5 (Grade 11) English learners. It uses the Unit 6 *“A History of the Future”* Part A and Part B words, mixed with easy everyday words that act as traps. Students look at 16 word tiles and find 4 secret groups of 4. Every group they find switches on a firewall beam around Glitch. Four beams and Glitch is locked!

▶ **Play it:** `https://<your-username>.github.io/<repo-name>/`

---

## How to play

1. Look at the 16 words.
2. Choose **4 words** that go together, then press **Submit**.
3. Say your answer in English: *“We choose coffee, tea, juice and milk… because they are drinks!”*
4. Right group: a firewall beam switches on and your team gets points.
   Wrong group: Glitch laughs and the turn passes. **One away** means 3 of your 4 words are right.
5. Find all 4 groups to lock up Glitch and finish the mission.

## Game modes

| Mode | How it works |
|---|---|
| **Team battle** | 2–4 robot teams take turns. Points, steals, hot streaks, clues and a timer. The last mission is worth double points. |
| **Whole class** | Everyone works together, like the New York Times game. Each mistake breaks a lock. Four broken locks and Glitch escapes! |

### Scoring (team battle)

| Action | Points |
|---|---|
| Find a group | 2 (4 in the final mission) |
| Name the group in English | +1 (the teacher presses the button) |
| Hot streak (groups on two turns in a row) | +1 |
| Steal (the team before you was one away, and you find a group) | +1 |
| Clue | Each team has 2. A clue shows the name of one group. |
| Shuffle | Free. Mixes the tiles; the groups stay the same. |

## The 8 missions

| # | Mission | Unit 6 words used |
|---|---|---|
| 1 | The robot factory | totally, absolutely, altogether, robotic, mechanical |
| 2 | The smart home | actually, seriously, advantage, disadvantage |
| 3 | The time machine | digital, analog, surprisingly, pleasure |
| 4 | The robot café | especially, couple |
| 5 | Choices, choices | alternative, rather, acceptable |
| 6 | The space station | absolutely, digital, analog, couple |
| 7 | Robot pets | rather |
| 8 | The final reboot (double points) | surprisingly, especially, seriously, actually, mechanical, robotic, digital, analog, pleasure |

**Unit 6 Part A:** especially, absolutely, altogether, seriously, totally, actually, pleasure, surprisingly
**Unit 6 Part B:** rather, alternative, couple, acceptable, advantage / disadvantage, mechanical, robotic, digital / analog

When a group is solved, the meanings of its Unit 6 words appear under the board.

## Features

- 🤖 Cartoon robot teams and Glitch, the villain virus
- 🔒 A firewall beam for every group found
- 🎵 Techno music made live in the browser (no audio files). It speeds up when time is almost up.
- ⏱️ Turn timer (off, 30, 45, 60, 90 seconds, or your own)
- 🎉 Confetti, screen flashes, combo and lead-change banners
- 👥 “Which pair chooses” display for big classes
- 🔑 Teacher answer keys
- 🌙 Light and dark mode
- 📱 Works on a projector, laptop, tablet or phone

## Teacher tips

- **Big class (30 students):** use Team battle with 2 teams and turn on “Show which pair chooses”. The team talks, then the pair on screen says the four words in English.
- **Make them talk:** only accept an answer when the team says *“We choose ___ because ___.”*
- **Naming bonus:** press the +1 button when a team names the group in English.
- **Answer keys:** open *Teacher: answer keys* on your laptop only, not on the projector.
- **Time:** each mission takes about 5–7 minutes. Choose which missions to play on the setup screen.

## Put it online with GitHub Pages

1. Create a new repository on GitHub (for example `M5-robo-links`).
2. Upload `index.html` and this `README.md`.
3. Go to **Settings → Pages**.
4. Under **Branch**, choose `main` and `/ (root)`, then press **Save**.
5. After about a minute, your game is live at `https://<your-username>.github.io/M5-robo-links/`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game in one file (HTML, CSS and JavaScript) |
| `README.md` | This file |

The game needs no install and no server. It only loads the Google Fonts *Fredoka* and *Nunito*. Without internet it still works, with standard fonts.

## Change the words

All the puzzles are in `index.html`, in the `PUZZLES` list. Each mission looks like this:

```js
{name:'The robot café',groups:[
  {title:'Most of all',words:['especially','mainly','mostly','particularly']},
  {title:'Two',words:['couple','pair','double','twins']},
  {title:'Drinks',words:['coffee','tea','juice','milk']},
  {title:'A robot waiter can…',words:['serve','cook','clean','carry']}]},
```

Each mission needs exactly 4 groups of 4 words, and no word can appear twice in the same mission. Word meanings are in the `MEAN` list just above it.

---

Made for M5 English · Unit 6: A History of the Future
