# herculesggimenes

## Write an article or book review

1. Create a folder such as `writing/my-title/` and copy [`templates/article.html`](templates/article.html) into it as `index.html`.
2. Edit the two titles, the date, and the body. For a book review, add the book's title and author below the date. Use standard HTML for headings, lists, quotes, images, and code. The template loads the shared stylesheet.
3. Add a link to `my-title/` in [`writing/index.html`](writing/index.html) under **Articles** or **Book reviews**. For the first book review, replace the empty message with a list like this.

```html
<ul class="writing-list" role="list">
    <li>
        <h3><a href="my-title/">Review title</a></h3>
        <p class="writing-meta">Book by Author Name</p>
        <p>A short description of the review.</p>
    </li>
</ul>
```

## Add an external link

Copy an entry in [`writing/index.html`](writing/index.html) and update the title, URL, and description. Use **Articles** for your writing published elsewhere and **Links** for saved resources or mentions.

## Preview and publish

To preview, run `python3 -m http.server 8000 --bind 127.0.0.1` from the repo and open [the local archive](http://127.0.0.1:8000/writing/).

To publish, deploy the repository root to your static host. If the host is connected to GitHub, push your changes to the branch it deploys.
