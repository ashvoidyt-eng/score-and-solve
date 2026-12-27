# Score & Solve

Sports, math, and science website built from the supplied HTML artifact.

## Website

The site is published with GitHub Pages at:

<https://ashvoidyt-eng.github.io/score-and-solve/>

For the first deployment, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. Then rerun the **Publish and refresh Score & Solve** workflow from the Actions tab.

## Daily Claude updates

The scheduled GitHub Actions workflow refreshes sports stories and study mini-lessons once per day, then publishes the result. To enable it:

1. Create an Anthropic API key.
2. In this repository, open **Settings → Secrets and variables → Actions**.
3. Add a repository secret named `ANTHROPIC_API_KEY`.
4. Use **Actions → Publish and refresh Score & Solve → Run workflow** to publish the first generated update.

The workflow also runs daily at 06:00 UTC. Claude searches for current sports stories and generates new study material; API use may incur charges. Generated updates are stored in `daily-content.json`. Existing page layout and interactive features are kept separate from generated content.

The daily sections add new coverage and lessons across the sports and study pages; they do not replace the site's original static records, quizzes, or book chapters.
