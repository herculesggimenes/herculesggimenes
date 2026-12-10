# herculesggimenes

## Add to Writing

The homepage's **Links** section includes **Writing**, which opens [`writing/index.html`](writing/index.html).

- **Published elsewhere.** Copy an entry under Articles and change its title, original URL, publication, date, and description.
- **Published here.** Create `writing/<slug>/index.html` using the template below. Add an Articles entry with `href="<slug>/"` and use the same title and date on both pages.
- **Saved link.** Copy an entry under Links. Add the URL, source, and a sentence about why you saved it.

For an article published here, use this template and replace the sample title, date, and text.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Article title · Hercules Gimenes</title>
    <link rel="stylesheet" href="../../styles.css">
</head>
<body>
    <main>
        <article>
            <header class="intro">
                <a href="../">Writing</a>
                <h1>Article title</h1>
                <p class="writing-meta"><time datetime="2026-12-10">Dec 10, 2026</time></p>
            </header>
            <p>Article text goes here.</p>
        </article>
    </main>
</body>
</html>
```

To preview, run `python3 -m http.server 8000 --bind 127.0.0.1` from the repo and open [the local archive](http://127.0.0.1:8000/writing/).

To publish, deploy the repository root to your static host. If the host is connected to GitHub, push your changes to the branch it deploys.
