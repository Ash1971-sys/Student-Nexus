# Student Nexus

## Overview

Prospective students can explore hostel life, dining, sports and coding activities on one page. A photo carousel lets visitors browse the campus before deciding what to explore in person.

## Tech stack

HTML, CSS, Tailwind CSS via CDN and vanilla JavaScript. The [carousel script](script.js) handles navigation without a frontend framework.

## Quick start

Open [index.html](index.html) directly or serve it locally with Python 3.

```sh
git clone https://github.com/Ash1971-sys/Student-Nexus.git
cd Student-Nexus
python -m http.server 8000 --bind 127.0.0.1
```

## Preview

Visit [Student Nexus](http://127.0.0.1:8000/). Use **Next** on the last slide to return to the first. Some images and Tailwind require internet access.

The HTML refers to `styles.css` while the bundled stylesheet is named `style.css`. To preview the local styles, update that link in your local copy of `index.html`.

<!-- Add a screenshot showing the campus carousel and facility cards. -->

## License

The original HTML, CSS and JavaScript are available under the [MIT License](LICENSE). Photos, logos and third-party resources are excluded from this grant.
