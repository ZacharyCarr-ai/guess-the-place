Guess the Place 🌍 (Version 2 - Planning on using Gemini API to run random locations through and not be dependent on claude sign-on)

A browser guessing game where absurd clues lead you to a mystery location. Every wrong guess unlocks a new clue, and the fewer clues you need, the more points you earn.

Play it: https://ZacharyCarr-ai.github.io/guess-the-place/

No account or install needed. It runs in any modern browser, on desktop or phone.

How it works
Each round picks a random place from a built-in list of 14 landmarks and cities.
You get 5 clues, ordered from deadpan and ridiculous to nearly obvious.
A correct guess is worth 5 points on the first clue, down to 1 on the last.
After each round you get a fun fact and a shareable emoji result like 🟥🟥🟩⬜⬜.
Your best score is saved in your browser.
Built with
Plain HTML, CSS, and JavaScript in a single file (index.html), with no frameworks or build step
Clues written with the help of Claude (Anthropic's AI assistant)
Hosted on GitHub Pages
Adding a place

Open index.html and copy an entry in the PLACES list. Each entry has a name, a list of accepted answers, five clues from hardest to easiest, and a fun fact.

Ideas for next
A daily puzzle that everyone can compare results on
More places and categories (landmarks, countries, cities)
Live AI-generated clues through a small backend, so every round is new
A distance-based "hot or cold" hint
Why I built it

I work in data analytics and wanted a fun project to learn how to build and ship something with AI, from idea to public link.
