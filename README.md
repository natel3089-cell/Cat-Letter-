# Cat Letter

An ASCII-art cat walks into a dark terminal carrying a rose and a little note. It sits down, the note unfolds into a card, and a message types itself out. Made to send as a link and open on a phone.

## Change the message

Open `index.html` and edit this line near the top of the script:

```js
const DEFAULT_MESSAGE = "My love,\n\nI just want you to know ...";
```

`\n` starts a new line, and `\n\n` leaves a blank line between paragraphs. A long letter is fine: the card grows to fit the screen and scrolls if it runs out of room. Tapping the card skips the typing.

You can also set the message in the link without editing the file: add `#` and the text with dashes for spaces, for example `.../#happy-birthday`.

## Share it as a link

1. In this repo, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
3. After a minute GitHub shows the site's address (`https://<username>.github.io/<repo>/`). Send that link on Discord; it opens in Safari on an iPhone.

GitHub Pages on a private repo needs a paid GitHub plan. On a free account, make the repo public first, or use the claude.ai artifact link instead.

`preview.png` is the picture Discord shows under the link. It's only used once the site is live on GitHub Pages.
