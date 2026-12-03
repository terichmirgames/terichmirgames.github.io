# Terichmir Games website

The studio's website: a home page, and for each game its own pages (privacy policy, terms,
account deletion), which Google Play needs. Plain HTML, no build step, hosted free with
GitHub Pages at https://terichmirgames.github.io/

```
index.html            the studio home page (list of games)
style.css, favicon.png
dasher/               Dasher's pages
  index.html  privacy.html  terms.html  delete-account.html  dasher-icon.png
```

A new game gets its own folder with the same four pages (copy dasher/ and edit).

## Put it online (once)

1. Sign in at github.com as **terichmirgames**.
2. Click **+** (top right) › **New repository**. Name it exactly
   **`terichmirgames.github.io`**, set it to **Public**, and click **Create repository**.
3. On the new repository's page, click **uploading an existing file**. Drag in everything from
   this folder, **including the `dasher` folder** (drag the folder itself so it keeps its name).
   Click **Commit changes**.
4. Go to **Settings** › **Pages**. If Source isn't already set, choose **Deploy from a branch**,
   branch **main**, folder **/ (root)**, and **Save**.
5. After a minute or two the site is at https://terichmirgames.github.io/

## Dasher's links (for Play Console; already in the game)

- Privacy policy: https://terichmirgames.github.io/dasher/privacy.html
- Account deletion: https://terichmirgames.github.io/dasher/delete-account.html
- Terms: https://terichmirgames.github.io/dasher/terms.html

## Changing a page

Open the file on GitHub, click the pencil (Edit), change it, and **Commit changes**. The site
updates in a minute. Keep page names the same: the links are inside the released game.
