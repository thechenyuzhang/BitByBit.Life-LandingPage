# BitByBit.Life · Workplace wellness landing page

An early landing page exploring how employees might fit movement and recovery into a workday. The design asks visitors to make one decision about whether to book a conversation.

## Inspect the visitor journey

From the repository root, serve the static files locally.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`. Resize the window and tab through the hero section. The **Book a call** link points to an external calendar. You can inspect its destination without submitting a booking. The older learning and teaching signup links are commented out.

## Where to edit

- [index.html](index.html) contains the active copy and the call to action. Several sections of the original layout remain in HTML comments.
- [css/style.css](css/style.css) is the stylesheet loaded by the browser. [SCSS sources](scss/) and a Prepros configuration are included for editing.
- [js/main.js](js/main.js) initializes the page interactions.
- [single.html](single.html) retains a sample article from the Colorlib template. It is separate from the main visitor flow.

The site uses [Colorlib](https://colorlib.com/) template assets and external fonts. It includes no account system, booking backend or evidence of health outcomes. The external calendar’s current availability is unverified.
