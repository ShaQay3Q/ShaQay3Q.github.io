#Shaghayegh Sahandi · Portfolio#

My personal website and a place to practise semantic HTML, accessible navigation and responsive CSS. I’m building a portfolio I can share professionally while learning how browser layout works.

##Current state##

The desktop layout pairs an illustrated portrait with a scrollable reading area. Home is visible by default. The other sections still use the HTML hidden attribute, so following a fragment link alone won’t reveal them yet.
Run locally
Open index.html in a browser. No build step is required. To preview through a local server, run this from the repository root with Python 3 installed.
python3 -m http.server 8000 --bind 127.0.0.1
Open http://127.0.0.1:8000/. Press Ctrl+C in the terminal to stop the server.
Project notes
- [Roadmap](ROADMAP.md) tracks progress and describes the next design session.
- [Decisions](DECISIONS.md) explains the choices behind the site and what remains open.
- [Learning journal](LEARNING.md) records code changes, why they work and how to test them.