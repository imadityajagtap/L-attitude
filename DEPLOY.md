# How to Deploy "BrainBrawl"

Your "BrainBrawl" application is a static website (HTML/CSS/JS), which makes it incredibly easy and free to host.

Here are the two best options:

## Option 1: Netlify Drop (Easiest - Drag & Drop)
**Best for:** Instant hosting without any setup or accounts.

1.  **Locate Your Folder**: Find the folder `Lattitude` on your desktop (`C:\Users\Aditya\OneDrive\Desktop\Lattitude`).
2.  **Go to Netlify**: Open [app.netlify.com/drop](https://app.netlify.com/drop) in your browser.
3.  **Drag & Drop**: Simply drag the entire `Lattitude` folder onto the "Drag and drop your site folder here" area.
4.  **Done!**: Netlify will instantly generate a live link (e.g., `https://relaxed-babbage-123456.netlify.app`).
    *   *Tip*: You can rename the site in "Site Settings" to something like `brainbrawl-round1.netlify.app`.

## Option 2: GitHub Pages (Best for Long Term)
**Best for:** Version control and keeping your code safe.

1.  **Create a Repository**: Go to [github.com/new](https://github.com/new) and name it `brain-brawl`.
2.  **Upload Files**:
    *   Click "uploading an existing file".
    *   Drag all files inside your `Lattitude` folder (`index.html`, images, etc.) into the upload area.
    *   Click **"Commit changes"**.
3.  **Enable Pages**:
    *   Go to **Settings** > **Pages** (on the left sidebar).
    *   Under **Source**, select `Deploy from a branch`.
    *   Select `main` (or `master`) branch and `/root` folder.
    *   Click **Save**.
4.  **Live Link**: In a few minutes, your site will be live at `https://your-username.github.io/brain-brawl`.

## Critical Check Before Deploying
Ensure all your image files are in the same folder as `index.html` and named correctly:
*   `new_logo.png`
*   `lattitude_logo.jpg`
*   `Confetti.json`

If images are missing on the live site, check that the filenames match exactly (case-sensitive on servers!).
