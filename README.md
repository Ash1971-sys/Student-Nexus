# Student Nexus

A campus website prototype for prospective students. Browse the image carousel and explore hostel facilities, dining, sports and coding culture.

**Key technologies** · HTML, CSS, Tailwind CSS and vanilla JavaScript. Python is optional for local preview.

## How to run

Open [index.html](index.html) in a browser, or run the following command from the repository root with Python 3 installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost on port 8000](http://127.0.0.1:8000/). The page loads Tailwind CSS and some images from external sites, so the full preview needs an internet connection.

## Explore the implementation

- [Page layout](index.html) contains the campus sections, images and carousel controls.
- [Carousel script](script.js) tracks the active slide and moves the image strip when a visitor clicks the previous or next button.

To check the carousel, advance through the last slide and then go back from the first. Repeat at a narrow browser width to check the layout.
