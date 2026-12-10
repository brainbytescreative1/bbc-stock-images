# BBC Stock Image Library

A searchable gallery of the stock images Brain Bytes Creative has downloaded, grouped by category. It has 3,139 images: 2,457 from iStock and 682 from Google Drive (as of December 2026).

**Live site:** https://brainbytescreative1.github.io/bbc-stock-images/

**Spreadsheet:** [iStock Image Categories](https://docs.google.com/spreadsheets/d/1WpOyx3owvhTnR825aGmupAAfNH7O3mp_xPFLEUB7yYc/edit), on the **Downloads** tab. Only people the sheet is shared with can open it.

## How it stays up to date

The site has no image list of its own. It reads everything from the spreadsheet, so to change the site you edit the spreadsheet. Nothing in this repo needs to change.

Each time the site opens (or someone clicks **Refresh**), it reads the Downloads tab's "Publish to web" CSV copy. That copy is read-only and doesn't expose the sheet itself. Google republishes it a few minutes after each edit, so a change shows up on the site within about 5 minutes. If it hasn't appeared yet, wait a few minutes and click **Refresh** on the site.

The Downloads tab must keep these column headers (order doesn't matter):

| Column | What goes in it |
|---|---|
| Preview | `=IMAGE("thumbnail address")`, which shows the photo in the sheet |
| Category | The folder or category name. A new name becomes a new category on the site |
| Title | A short description, used by the site's search |
| Link | The image's page on iStock, or its Google Drive file. The site's **Copy link** button copies this |
| Thumbnail URL | Filled in automatically from Preview. Don't type in it |
| Alt Text | Optional. A one-sentence description of what the image shows, for use as alt text. The site shows it on the card with a **Copy alt text** button and includes it in search |

## Updating the spreadsheet

All changes happen on the **Downloads** tab of the spreadsheet.

**Add an image**

1. Open the image's page on iStock, right-click the photo and choose **Copy image address**.
2. In a new row at the bottom, type `=IMAGE("` in the Preview column, paste the address and finish it with `")`.
3. Fill in Category, Title and Link, and Alt Text if you have it.

**Change an image's details:** edit its Category, Title, Link or Alt Text cell. Typing a category name that doesn't exist yet adds that category to the site's sidebar.

**Remove an image:** right-click the row number and choose **Delete row**. Delete the whole row rather than clearing some of its cells, so no half-empty card is left on the site.

**Don't:** rename, remove or add text to the column headers in row 1, rename the Downloads tab, or type in the Thumbnail URL column. Any of these can stop the site from loading the images.

The site picks up each change within about 5 minutes.

## Searching

The search box looks at each image's Title, Category and Alt Text. When you type several words, it shows only images that contain all of them, in any of those fields and in any order. Capital letters and punctuation don't matter, so "xray" also finds "X-ray". The Source and Category filters narrow the results further.

## Changing the page

Everything is in `index.html`. The data source is the `DATA_URL` line near the top of the script. GitHub Pages republishes within a minute or two of a push to `main`.
