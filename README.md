# Luu Tang Phuc Khang — academic website

Static site (no build step). Open `index.html` in a browser to preview.

## Update publications
Edit `publications.js`. Each paper is one `{ ... }` block:

```js
{
 "title": "Paper title",
 "authors": "A. Author, Luu Tang Phuc Khang, B. Author",
 "venue": "Journal name",
 "vol": "15 (3), 373",
 "year": 2026,
 "cites": 0,
 "first": false,          // true if first author
 "cat": "life",           // life | env | plant | edu
 "type": "intl",
 "doi": "10.xxxx/xxxxx",  // used for the Publisher button
 "abs": "Abstract text",  // optional
 "img": "images/figure.jpg" // optional; put the image in /images
}
```

Update citation numbers at the top of the file (`window.PUB_META`).

## Publish on GitHub Pages
1. Create a repository named `<your-username>.github.io`.
2. Upload all files in this folder (keep the `images` folder).
3. Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
4. The site will be live at `https://<your-username>.github.io`.
