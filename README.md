# Anuj Reddy Aredla Portfolio

A static, single-page portfolio. Edit the content in `index.html` and the design in `styles.css`. The site uses system fonts and needs no build tools or dependencies.

## Preview in IntelliJ IDEA

1. Extract the ZIP. In IntelliJ IDEA, choose **File → Open** and select the extracted `anuj-portfolio` folder.
2. Open `index.html` in the editor and choose **Open in Browser** from the editor context menu or browser icon.

You can also open `index.html` directly in a browser or serve the folder with `python3 -m http.server 8000 --bind 127.0.0.1` and visit http://127.0.0.1:8000/.

## Publish with GitHub Pages

1. Review the site copy and confirm the contact email and LinkedIn profile are ready to share publicly.
2. Create a repository named `portfolio` under your GitHub account. Upload the files **inside** the extracted folder so `index.html` and `styles.css` sit at the repository root. Include `.nojekyll` and `.gitignore` when pushing from Git.
3. Open **Settings → Pages**. Under **Source**, select **Deploy from a branch**, then select `main` and `/(root)` and save.
4. When deployment finishes, open the URL shown in Settings → Pages and confirm the site loads. For the `anujreddyaredla` account and a repository named `portfolio`, the expected URL is https://anujreddyaredla.github.io/portfolio/.

Future commits to `main` will update the published site.

[GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Add a live project demo

In `index.html`, find the project's `project-actions` block. Replace its disabled button and status text with a link using the deployed application's URL.

```html
<a class="button demo-button" href="https://your-deployed-project.example">View demo</a>
```

Once PriceWatch Copilot ships, update its project status and description as well. Preview the link before pushing.
