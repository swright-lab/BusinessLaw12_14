# Contracts Final Prep (Chapters 12–14)

A study website with lessons, flashcards, a Decoy Lab, practice questions and a scantron-style exam.

## Files (upload all three)
| File | What it is |
|---|---|
| `index.html` | The website, including all lessons, vocabulary and questions |
| `media-config.js` | Where you paste your audio and video links |
| `README.md` | These instructions |

## Put it on GitHub Pages (about 5 minutes)
1. Sign in at github.com, then click **+** (top right) → **New repository**.
2. Name it (for example `contracts-final`), set it to **Public**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**. Drag in all three files, then click **Commit changes**.
4. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, and folder to **/ (root)**. Click **Save**.
5. Wait 1–2 minutes and refresh the Pages screen. Your link appears at the top, something like `https://YOUR-NAME.github.io/contracts-final/`.

## Add your audio and video
1. **Get a shareable link for each file.**
   - **YouTube:** uploading as **Unlisted** keeps it private to anyone without the link. Copy the link.
   - **Google Drive:** right-click the file → **Share** → under General access choose **Anyone with the link** → **Copy link**.
2. On GitHub, open `media-config.js` and click the **✏️ pencil** icon.
3. Paste each link between the quotation marks:
   ```js
   { title: "Audio overview", type: "audio", link: "https://drive.google.com/file/d/ABC123/view?usp=sharing" },
   { title: "Video lesson",   type: "video", link: "https://youtu.be/XYZ789" }
   ```
   You can also change the titles. To add more files, copy a whole `{ ... }` line, paste it below, and keep the comma between lines.
4. Click **Commit changes**. Your media appears on the **Listen & Watch** page within a minute or two.

Why links instead of uploading the files: GitHub's web uploader limits files to 25 MB, and audio and video files are usually larger.

## Good to know
- Progress (missed questions, traps, known flashcards, exam scores) is saved **in the browser on the device you use**. A different device or browser starts fresh.
- Read-aloud uses your browser's built-in voice. It works in Chrome, Edge and Safari.
- To add your own questions, open `index.html`, find `window.QUESTIONS`, copy an existing question in `QUESTIONS`, and edit it. In each option, `1` marks the correct answer, and a trap name marks a wrong answer.
