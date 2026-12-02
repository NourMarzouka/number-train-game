# قطار الأرقام — Number Train

لعبة لتعليم الأطفال (حوالي ٥ سنوات) الأرقام من ١ إلى ٢٠ بالعربية والإنجليزية. يلعب الطفل ألعاب الأرقام ويجمع القطع النقدية، ويشتري بها عربات لقطاره. كل عربة تحمل عددًا من الأشياء يساوي رقمها، وعند لمسها يعدّها القطار بصوت عالٍ.

A game for children around age 5 to learn the numbers 1 to 20 in Arabic and English. They play number games, earn coins and buy wagons for their train. Each wagon carries as many things as its number, and tapping it counts them out loud.

🤍 تصميم: نور الدين صلاح — صدقة جارية عن والديه، غفر الله لهما
Designed by Nour Eldin Salah — a sadaqah jariyah for his parents, may God forgive them.

## العب / Play

▶️ **العب مباشرة في المتصفح / Play in the browser:** https://nourmarzouka.github.io/number-train-game/
🎮 **كل الألعاب / All the games:** https://nourmarzouka.github.io/kids-learning-games/

⬇️ **تحميل للعب بدون إنترنت / Download for offline play:** https://nourmarzouka.github.io/number-train-game/portable/NumberTrain.html

بدون إنترنت: افتح الملف [`portable/NumberTrain.html`](portable/NumberTrain.html) في أي متصفح.
Offline: open [`portable/NumberTrain.html`](portable/NumberTrain.html) in any browser.

## ما في اللعبة / What's inside

- **Number games:**
  - 👂 Listen & choose
  - 🔢 Count & choose: tap the things to count them together
  - 🎈 Balloons
  - ✏️ Trace the number: a start dot, arrows and a demo for ١–٩ and 1–9
  - 🃏 Memory: match a number with that many things
- **Numbers to learn:** start with 1–3; a new number opens after every number so far has been answered right twice.
- **🚂 The train:** wagons 1–20, each opening once its number is learned, plus 7 engine colours. Tap a wagon: the train stops and counts its load. Tap the engine for "choo choo".
- **How numbers look:** Arabic shows ١ ٢ ٣ with 1 2 3 small underneath; English shows 1 2 3.
- **Voices:** every sentence is spoken in children's voices. Praise uses only أحسنت، بارع، مجتهد.
- **Parents area:** in the numbers book, press and hold «للأهل» to back up, restore or erase progress.

## للمطوّرين / For developers

- `index.html` is the game. The numbers are in `LETTERS_AR` / `LETTERS_EN` (shared code with the letter games), the shop is in `SHOP`, and the train is drawn by `locoSVG()` and `wagonHTML()`.
- `node tools/list_phrases.js`, then `python tools/make_voices.py`, record new sentences. `node tools/build_single.js` builds the offline file (it needs ffmpeg).
