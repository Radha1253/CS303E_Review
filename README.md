# CS303E Review

A Blooket-style quiz game for programming classes, where **indentation is visible**. Code in questions and answers is set in a monospace font with a guide line at every indent level, line numbers on question code, and a toggle that shows each space as a dot. That makes it useful for questions like "which version is indented correctly?" or "what does this loop print?"

The whole game is one file, `index.html`. There's no build step, no server to run, and nobody needs an account.

## Features

- **Live multiplayer with a game code.** The host projects the game; students join from their own laptops or phones with a 5-character code.
- **Pass-and-play.** Up to 8 players take turns on one screen.
- **Two modes:**
  - **Gold Quest:** a right answer opens one of three chests. A chest can give gold or double it, take some away, or steal from the leader. If a student hasn't picked a chest when the host moves on, one is picked for them at random.
  - **Classic:** points for right answers, plus bonuses for speed and streaks.
- **Code-aware editor.** In code boxes, Tab indents 4 spaces, Shift+Tab dedents, Enter keeps the current indent (and adds a level after a `:` or `{`), and Backspace removes one indent level at a time.
- **Answers can be plain text or code blocks.**
- **Review screen.** After a pass-and-play game, every missed question is shown with the player's answer next to the correct one.
- **Import and export** question sets as JSON.
- **Starter set:** 41 CS 303E Exam 3 review questions covering files, exceptions (`try`/`except`/`else`/`finally`), selection and insertion sort, linear and binary search, modules and `__name__`, and classes with inheritance.

## Hosting it (GitHub Pages)

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
4. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`. Share that link with your class.

You can also just open `index.html` in a browser to try it out.

## Running a live game

1. The host opens the page, clicks **Host live** on a set, and projects the screen.
2. Students open the same link, tap **Join live game**, and enter the code and their name.
3. The host clicks **Start game**. Each question ends when the timer runs out, when everyone has answered, or when the host clicks **Reveal answer**.
4. **Keep the host's tab open.** The host's browser runs the game, so closing it ends the game for everyone.

**How it connects:** players' browsers connect directly to the host's browser over WebRTC using [PeerJS](https://peerjs.com). PeerJS's free public server only introduces the browsers to each other; game data goes browser to browser.

**Network note:** some school and campus networks block direct browser-to-browser connections. If students get stuck on "Joining…", try a phone hotspot or a different network.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| 1–4 | Pick an answer |
| 1–3 | Pick a chest (pass-and-play) |
| Enter / Space | Next question (pass-and-play) |

## Question set format

Sets are saved in the browser you made them in (localStorage). Use **Export** to back them up or share them, and **Import** to load one, such as [`cs303e-exam3-review.json`](cs303e-exam3-review.json).

```json
{
  "title": "My set",
  "time": 30,
  "questions": [
    {
      "q": "What does this print?",
      "code": "for i in range(2):\n    print(i)",
      "answers": [
        { "t": "0\n1", "code": true },
        { "t": "1\n2", "code": true },
        { "t": "Error", "code": false }
      ],
      "correct": 0,
      "time": null
    }
  ]
}
```

- `time`: seconds per question for the set (`0` means no timer). A question's own `time` overrides it; `null` means use the set default.
- `answers`: 2 to 4 answers. Each can be an object as shown above, or just a string.
- `correct`: the index (0–3) of the right answer.

## License

MIT. See [LICENSE](LICENSE).
