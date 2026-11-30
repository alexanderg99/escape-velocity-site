# How to work on the Escape Velocity website

The live site updates automatically about a minute after any change is saved to this repository.

## Editing text (no coding needed)

All the homepage wording, links and emails are in **`content.txt`**.

1. Open **`content.txt`** in this repository on github.com.
2. Click the **pencil icon ✏️** (top right of the file).
3. Change the text **after** the `=` sign. Instructions are at the top of the file.
4. Click **Commit changes…**, write a short note (e.g. "Updated Hyperborea pitch"), and click **Commit changes** again.
5. Wait about a minute, then refresh the website.

Tips:
- Leaving a link or email empty hides its button. That's intentional, so the site never shows a button that goes nowhere.
- Made a mistake? Every change is kept. Open the file and click **History**, or ask whoever manages the repo to undo it.
- If someone else saved the file while you were editing, GitHub will ask you to combine the changes. Nothing is lost.

## Adding images

1. Open the **`images`** folder on github.com → **Add file → Upload files**.
2. Use the exact file names listed in `README.md` (e.g. `tank-1.jpg`).
3. Resize big images to about 2400px wide first. On a Mac: Preview → *Tools → Adjust Size*.

## Working on the design or code

1. Install **VS Code** and **GitHub Desktop**.
2. GitHub Desktop: **File → Clone repository → escape-velocity-site**.
3. Open the folder in VS Code and install the **Live Server** extension. Right-click `index.html` → **Open with Live Server** to preview.
   (Don't double-click `index.html`. The text in `content.txt` won't load that way.)
4. **Before you start each time:** in GitHub Desktop click **Fetch origin**, then **Pull**, to get everyone's latest changes.
5. When done: write a summary in GitHub Desktop → **Commit to main** → **Push origin**. The live site updates in about a minute.

For bigger changes, create a **branch** in GitHub Desktop, push it, and open a **pull request** on github.com. That lets others review your changes before they go live.
