# Norivoka · 노링

**Practice English from a Korean cue.** Read a sentence, type the missing English word, then come back to the ones you missed.

[Open 노링](https://noriya1302.github.io/norivoka/) · [Run locally](#run-locally) · [Contribute](#contribute) · [Privacy policy (한국어)](https://noriya1302.github.io/norivoka/privacy.html)

| Daily plan | Fill in the blank | Grammar lessons |
| :---: | :---: | :---: |
| <img src="docs/screenshots/dashboard.png" width="240" alt="Home screen with three new words and a writing session"> | <img src="docs/screenshots/practice.png" width="240" alt="Korean prompt with 확인해 highlighted and a missing verb in Please ___ the start time"> | <img src="docs/screenshots/lessons.png" width="240" alt="Grammar path with subject–verb agreement, relative clauses and participles"> |

*Mobile screenshots from a local guest session. The three-word demo set uses original examples. The live vocabulary catalog can change.*

## Why I built it

I started Norivoka while preparing for high school English exams in Korea. Recognizing a word on a list is one skill. Finding the right word when you have to write a sentence is another. I wanted to practice that second step on my phone and keep track of what I needed to try again.

The app now goes by **노링 (Noring)**. The repository and web address still use **Norivoka**. The interface and explanations are in Korean.

## Try a session

Choose **먼저 둘러볼게요** (explore first) if the introduction appears. If prompted to sign in, **로그인 없이 계속하기** opens guest mode.

> 시작 시간을 **확인해** 주세요.
> Please **_____** the start time.

Type **confirm**. The highlighted Korean phrase gives you a clue, and the rest of the English sentence tells you which form fits.

- **Vocabulary** — Choose a word set under **학습 범위**, then tap **학습 시작**. Ask for a hint, star a word or listen to the sentence on supported devices. Missed words return during the session. Correct answers move the next review further out.
- **Grammar** — Open **문법 → 전체**, choose a starting level and work through a lesson. Try the 60-second **O/X** game for a quick check.
- **Writing and reading** — Practice written responses with **서술형** and rebuild English sentences from Korean translations in the passage exercises.
- **Review** — Use **단어장** to filter words by progress and **분석** to check accuracy. **노리 블록** combines a block puzzle with vocabulary questions.

Guest progress stays in the current browser. Sign in to sync progress across devices. You can add the app to your phone’s home screen from a supported browser.

## What the numbers cover

The [December 22, 2026 reminder run](https://github.com/noriya1302/norivoka/actions/runs/50991342656/job/157422392609) counted **2 account records** in the notification collection. The [reminder script](.github/nori/push.mjs) counts a record even if it has no active device. This metric cannot establish total registrations, daily active learners or guest usage. No verified totals for those metrics are available here.

The [v92 grammar bundle](grammar.v92.js) contains **16 lessons**, **57 grammar tips** and **59 practice items**. The [reading bundle](passages.ec7ea7475a.js) contains **43 passages**.

## Run locally

You need Git, Python 3 and a modern browser. The web client has no build step.

```sh
git clone https://github.com/noriya1302/norivoka.git
cd norivoka
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) and try **문법 → 전체** as a guest. On Windows, use `py -m http.server 8000 --bind 127.0.0.1` if needed. Stop the server with **Ctrl+C**.

**A local server still uses the configured Firebase project when online.** For an isolated UI test, block external requests and keep localhost available. The bundled grammar lessons work without a Firebase login. A fresh offline session can show zero vocabulary words because the app loads published sets from Firestore and caches them locally. Use a separate Firebase project for tests that write data. Never use production accounts for test writes.

## How it works

| Component | Implementation |
| --- | --- |
| Web client | [index.html](index.html) contains the HTML, CSS and JavaScript for navigation, exercises and review scheduling. |
| Study data | Versioned JavaScript files supply grammar and reading material. Firestore supplies published word sets. |
| Progress | The client uses localStorage for guest progress, Firebase Authentication for sign-in and Cloud Firestore for account data. |
| Installation and caching | [manifest.webmanifest](manifest.webmanifest) configures the installed app. [sw.js](sw.js) caches the app shell and handles push notifications. The client registers it over HTTPS only. Account operations require a connection. |
| Deployment | GitHub Pages serves the web client. [GitHub Actions](.github/workflows/) runs scheduled notification jobs using Node.js. |

## Contribute

1. [Open an issue](https://github.com/noriya1302/norivoka/issues) with the screen name, browser, device, steps to reproduce and expected result. A short Korean or English report is welcome. Remove names and account details from screenshots.
2. Fork the repository, create a branch and run the app locally. Keep each change focused on one behavior.
3. Check the changed screen on a narrow phone viewport and a desktop. For progress changes, complete a guest exercise, reload and check that the result persists. For caching changes, test over HTTPS and review the cache version in `sw.js`.
4. [Open a pull request](https://github.com/noriya1302/norivoka/compare) explaining the change and what you tested. Include before-and-after screenshots for visual changes. Use original examples or material you have permission to share.

## Roadmap

Planned work, in no fixed release order.

- Add short speaking exercises that reuse words from the learner’s review queue.
- Build business English practice around requests, meeting changes and follow-up messages.
- Add TOEIC-style practice with original questions and connect missed answers to review.
- Make it easier to test the app with a small, redistributable practice set.

## Licensing

The [MIT License](LICENSE) applies only to original application code owned by `noriya1302`. This includes the HTML structure, CSS and JavaScript logic in `index.html`, the web app manifest, the service worker and original server and automation code. Keep the copyright and license notice with any copies or substantial portions of that code.

**Outside the MIT grant**

- **Study materials and datasets** — Textbook passages, translations, vocabulary collections, questions, answers and explanations are excluded, even when embedded in an HTML or JavaScript file. This includes the study content in `grammar.v92.js` and `passages.ec7ea7475a.js`, as well as remotely loaded sets. Check each source’s terms before reuse.
- **Visual assets** — The mascot, branding, icons, screenshots and other artwork are excluded.
- **Fonts and third-party code** — Their own licenses apply. [Pretendard](docs/licenses/Pretendard.txt) uses the SIL Open Font License 1.1.
