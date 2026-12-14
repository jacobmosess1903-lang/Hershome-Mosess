# Hershome Mosess J: Literary World

A static literary website for GitHub Pages. No installation, no paid service. Read slowly; you cannot permanently break anything because GitHub keeps every older version.

## 1. Download and extract
1. Download `hershome-literary-world.zip`.
2. Windows: right-click, **Extract All**. Mac: double-click. You now have a folder with `index.html` and others.

## 2. What each file and folder does
| Item | Purpose |
|---|---|
| `index.html` | Home page (hero, latest writings, sections) |
| `about.html`, `cv.html`, `gallery.html`, `contact.html` | The other main pages |
| `archive.html` | Searchable list of all writing |
| `poetry/index.html` | Searchable poetry library |
| `articles/` | One file per article. `article-template.html` is the blank copy |
| `poetry/` | One file per poem. `poem-template.html` is the blank copy |
| `assets/js/content.js` | **Your control panel**: name, links, list of articles/poems, drawings |
| `assets/js/site.js` | Makes menus, lists, search and gallery work. Do not edit |
| `assets/css/style.css` | Colours and fonts (top of file) |
| `assets/images/`, `assets/drawings/` | Your photo, article covers, drawings |
| `sitemap.xml`, `robots.txt` | Help Google find your pages |

The two pages named "sample" are examples. They carry a "noindex" line so Google ignores them until you replace the content.

## 3. Open it on your computer
Double-click `index.html`. It opens in your browser. Fonts need internet; without it, a similar serif is used. Refresh the page after each edit.

## 4. Create a GitHub account
1. Go to github.com, click **Sign up**.
2. Enter email, password and a simple username (it becomes your address). Confirm the email.

## 5. Create the repository
1. Click **+** (top right), then **New repository**.
2. Name it exactly `yourusername.github.io` (example `hershome.github.io`). Choose **Public**. Click **Create repository**.

## 6. Upload all files
1. Click **uploading an existing file**.
2. Open the extracted folder, select everything inside, and drag it all into the page (folders included).
3. Click **Commit changes**.

## 7. Turn on GitHub Pages
**Settings**, then **Pages**. Under Source choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.

## 8. Your public address
Wait 1 to 3 minutes and refresh the Pages screen. It says "Your site is live at https://yourusername.github.io".

**Important, once:** every page contains the placeholder `https://YOUR-USERNAME.github.io/` (for Google). Replace it with your real address in each page, in `sitemap.xml`, and in `robots.txt`. In GitHub open a file, click the pencil, press Ctrl+F, search `YOUR-USERNAME`, and replace. Do the same inside `assets/js/content.js` only for the links you set.

## 9. Replace your photograph
1. Rename your photo `profile.jpg`. Upload it into `assets/images` (**Add file**, **Upload files**).
2. Open `index.html`, search `profile.svg`, change `assets/images/profile.svg` to `assets/images/profile.jpg`. Also change the `alt="..."` text beside it to describe your photo. Commit.

## 10. Add an article
1. Open the `articles` folder, open `article-template.html`, copy all its text.
2. **Add file**, **Create new file**. Name it like `articles/on-loneliness.html` (lowercase, hyphens, no spaces). Paste. Edit the title, subtitle, category, date, paragraphs and the three places that say `articles/...` (search `data-url`).
3. Delete the line `<meta name="robots" content="noindex">` and the "Sample draft" badge.
4. Upload your cover image to `assets/images`, and put its name in the page.
5. Open `assets/js/content.js`. Copy the article block in `ENTRIES`, paste it after the last `},` and edit: `url`, `title`, `subtitle`, `date` (`2026-03-15`), `category` (copy one from the list at the top), `tags`, `image`, `summary`. Delete the `sample: true` line.
6. Commit. It now appears on the home page, in the archive and in search, with related and previous/next links automatic.

Paragraphs are written as `<p>Your text.</p>`. Subheadings: `<h2>Heading</h2>`. Quotations: `<blockquote>Text</blockquote>`.

## 11. Publish a poem
Same as step 10, but copy `poetry/poem-template.html` to `poetry/my-poem.html`. Each stanza goes in its own `<p>` block; line breaks you type are kept. In `content.js` use `type: "poem"` and a poetry category.

## 12. Add a sonnet
Make it as a poem (step 11) and set `category: "Sonnets"`. Add `"sonnet"` to `tags`. Write the form in the note at the bottom of the poem page.

## 13. Upload a drawing
1. Rename the picture (example `sketch-tree.jpg`, no spaces, under 1 MB). Upload to `assets/drawings`.
2. In `content.js`, find `GALLERY`. Change `image` to `assets/drawings/sketch-tree.jpg`, then the title, caption, description and `alt` (a sentence describing the picture). Copy a block to add more. Clicking enlarges it.

## 14. Update your CV
Open `cv.html`. Replace each line in [brackets]. Save your PDF as `cv.pdf` into `assets`; the download button then works.

## 15. Change navigation and categories
- Menu: top of `assets/js/site.js`, the `nav` list (this is the one exception to "do not edit"; change only the words).
- Categories: `categories` in `content.js`. Add or rename words inside the quote marks.
- Name, email, YouTube and Instagram: top of `content.js`.

## 16. Edit directly on GitHub
Open the file, click the **pencil**, edit, click **Commit changes** twice. Wait one minute and hard-refresh (Ctrl+Shift+R).

## 17. Add a new page to the sitemap
Open `sitemap.xml`. Copy the `<url>...</url>` example line, remove the comment marks, and change the address to your page. Commit. Then in Google Search Console (free) add your site and submit `sitemap.xml`.

## 18. Troubleshooting
- **404 page:** wait a few minutes; check `index.html` is at the top level of the repository.
- **Image missing:** the name must match exactly, capitals and extension included.
- **New article not in lists:** you forgot step 10.5, or a comma is missing between blocks in `content.js`. Every block ends with `},` except the last one.
- **Everything looks plain or lists empty:** a quote mark or comma in `content.js` is broken. Use **History** on the file to restore.
- **Google does not show the site:** Search engines decide this themselves. Indexing depends on their processes, content quality, reputation and time, and no ranking can be promised. Using your name consistently, publishing regularly, and submitting the sitemap helps.
- **Google shows sample pages:** remove the `noindex` line only from real pages.
