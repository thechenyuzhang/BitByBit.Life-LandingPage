# BitByBit.Life · A workplace wellness landing page

The June 2019 page asks a busy visitor to do one thing, **book a call** about fitting movement and recovery into a workday. The most revealing part of [the HTML](index.html) is what disappeared from the visitor’s choices. The learning and teaching signups remain in comments.

| Archived version | What the visitor is invited to consider |
| --- | --- |
| [June 2019 · This page](index.html) | Could a workplace make time for movement during the day? |
| [November 2019 · B3LandingV2](https://github.com/thechenyuzhang/B3LandingV2) | What might a voice companion offer? |

The dates refer to the original repository snapshots. The pages document two pitches under the same brand. They provide no conversion or health outcome data.

## Inspect the visitor journey

From the repository root, serve the static files locally.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/`. Resize the window and tab through the hero section. The **Book a call** link points to an external calendar. You can inspect its destination without submitting a booking.

<details>
<summary>Source files and template credits</summary>

- [index.html](index.html) contains the active copy and the call to action. Several sections of the original layout remain in HTML comments.
- [css/style.css](css/style.css) is the stylesheet loaded by the browser. [SCSS sources](scss/) and a Prepros configuration are included for editing.
- [js/main.js](js/main.js) initializes the page interactions.
- [single.html](single.html) retains a sample article from the Colorlib template. It is separate from the main visitor flow.

The site uses [Colorlib](https://colorlib.com/) template assets and external fonts. It includes no account system or booking backend. The external calendar’s current availability is unverified.

</details>
