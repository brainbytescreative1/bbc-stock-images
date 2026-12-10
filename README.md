# BBC Stock Image Library

A searchable gallery of the iStock images Brain Bytes Creative has downloaded, grouped by category.

**Live site:** https://brainbytescreative1.github.io/bbc-stock-images/

## How it stays up to date

The page has no image list of its own. Each time it opens (or someone clicks **Refresh**), it reads the **Downloads** tab of the "iStock Image Categories" Google Sheet. It reads the tab's "Publish to web" CSV copy, which is read-only and doesn't expose the sheet itself. Google republishes that copy a few minutes after each edit, so a change shows up on the site within about 5 minutes. Nothing in this repo needs to change.

The sheet must keep these column headers on its Downloads tab (order doesn't matter):

| Column | What goes in it |
|---|---|
| Preview | `=IMAGE("thumbnail address")`, which shows the photo in the sheet |
| Category | The folder or category name. A new name becomes a new category on the site |
| Title | A short description, used by the site's search |
| Link | The image's page on iStock, or its Google Drive file |
| Thumbnail URL | Filled in automatically from Preview. Don't type in it |
| Alt Text | Optional. A one-sentence description of what the image shows, for use as alt text. The site shows it on the card with a **Copy alt text** button and includes it in search |

## Searching

The search box looks at each image's Title, Category and Alt Text. When you type several words, it shows only images that contain all of them, in any of those fields and in any order. Capital letters and punctuation don't matter, so "xray" also finds "X-ray". The Source and Category filters narrow the results further.

## Adding an image

1. Open the image's page on iStock, right-click the photo and choose **Copy image address**.
2. In a new row of the sheet, type `=IMAGE("` then paste the address and finish it with `")`.
3. Fill in Category, Title and Link, and Alt Text if you have it.

## Changing the page

Everything is in `index.html`. The data source is the `DATA_URL` line near the top of the script. GitHub Pages republishes within a minute or two of a push to `main`.
