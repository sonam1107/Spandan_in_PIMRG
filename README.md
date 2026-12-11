# Spandan 2K26

Website for **Spandan**, the annual national-level cultural and technical fest of Prestige Institute of Management & Research (PIMR), Gwalior. It has a home page with every event and a separate page for each event, with its poster, date, venue, prizes, coordinators and a live countdown.

Plain HTML, CSS and JavaScript. No framework and no build step: the pages open straight in a browser.

![Home page](docs/screenshots/home.jpg)

| Events | Event page | Phone |
| --- | --- | --- |
| ![Event cards on the home page](docs/screenshots/events.jpg) | ![Best Manager event page](docs/screenshots/event-page.jpg) | ![Home page on a phone](docs/screenshots/mobile.jpg) |

**Built with:** HTML5 · CSS3 (flexbox, grid, gradients, `clamp()` for font sizes) · vanilla JavaScript

## Features

- **Home page:** fest introduction, highlight video and a card with a poster for every event
- **16 event pages:** Angels & Devils, DJ Night, Kirdaar, Best Manager, IT Quiz, Goonj, Chhavi, Chitrakala, Zayka, Open Mic and more
- **Live countdown** on each event page, read from the event's date. After the start time it changes to a thank-you message
- **Poster zoom:** click a poster to see it full screen, then click again or press Esc to close it
- **Prize money and coordinators** on each event page, with tap-to-call phone numbers
- **Responsive:** works on phones, tablets and desktops

## Run it on your computer (step by step)

### 1. Get the code

```bash
git clone https://github.com/sonam1107/Spandan_in_PIMRG.git
cd Spandan_in_PIMRG
```

Or click **Code → Download ZIP** on GitHub and unzip it.

### 2. Open the home page

The quickest way is to double-click `spandanFront/openning.html`. It opens in your browser.

### 3. Or run a small local server (recommended)

A local server avoids browser limits on pages opened straight from a file, for example with videos. Run this inside the project folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/spandanFront/openning.html>. Press Ctrl+C in the terminal to stop the server.

On Windows, use `python` instead of `python3`. If Python is not installed, the **Live Server** extension in VS Code works too: right-click `openning.html` and choose **Open with Live Server**.

## Folders

| Path | What is inside |
| --- | --- |
| `spandanFront/` | The pages. `openning.html` is the home page; every other page is one event |
| `spandanFront/event.js` | Countdown and poster zoom used on the event pages |
| `css/` | `firstPage.css` (home), `it_quize.css` and `event_extra.css` (event pages), `styleforevents.css` |
| `events/` | Posters and videos |
| `profile_lab/` | More posters and a profile page |
| `docs/screenshots/` | Pictures used in this README |

## Adding an event

1. Copy an existing event page, for example `best_manager.html`, and change the details.
2. Add a card for it in `openning.html`.
3. Set `data-date` on `#countdown` to the event's date and time, so the countdown works.

## To do

- Registration links for events that only have a QR code on the poster
- New date for Human Snakes & Ladders (the poster is from 2025)
- Dates for DJ Night, Shahi Andaz and Kirdaar
