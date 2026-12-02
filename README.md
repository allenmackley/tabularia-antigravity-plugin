# Tabularia

Work on a [Tabularia](https://tabularia.app) manuscript from Antigravity. The plugin connects the agent to your Tabularia account and gives it skills for the editing jobs writers ask for most.

## Install

```sh
agy plugin install https://github.com/allenmackley/tabularia-antigravity-plugin
```

Then open `/plugin` in Antigravity, expand **tabularia** under Installed, and choose **Sign in**. You need a [Tabularia](https://tabularia.app) account.

## Use it

Once you are signed in, ask in plain words:

| Skill                   | Ask for                                                                     |
| ----------------------- | --------------------------------------------------------------------------- |
| `structural-read`       | "Does my structure work?" "Does the middle drag?"                           |
| `continuity-check`      | "Have I contradicted myself?" "Is the timeline consistent?"                 |
| `line-edit`             | "Tighten this chapter." "Fix the grammar in this scene."                    |
| `prose-read`            | "How does this read?" "Am I repeating myself?"                              |
| `natural-voice`         | "Make this sound less like AI." "Write it the way I would."                 |
| `review-triage`         | "What's waiting for me?" "Where did I leave off?"                           |
| `story-thread-draft`    | "Revise this thread across the book in a draft."                            |
| `story-sheets`          | "Make me a character list." "Update my character sheets from the book."     |
| `story-structure-beats` | "Put my Save the Cat beats where they really happen." "Name these Anchors." |
| `story-shape`           | "Which structure does my book fit?" "Map my draft onto the Hero's Journey." |
| `synopsis-and-query`    | "Write my synopsis." "Draft a query letter."                                |
| `opening-pages`         | "Would an agent keep reading?" "Does my first chapter hook?"                |
| `finish-the-book`       | "Add a title page and drop caps." "Make it look like a real book."          |
| `nonfiction-read`       | "Does my argument hold?" "Is my proposal ready?"                            |
| `article-edit`          | "Improve this blog post." "Is my headline working?"                         |
| `screenplay-read`       | "Give me coverage." "Is my script formatted right?"                         |

Antigravity's agent writes in a draft. Unless you point it at one of yours, it makes its own, and you compare that draft with your text in Tabularia and take its changes in whatever measure you like, from every one of them down to none. If you ask it to edit your text directly, Tabularia saves a Snapshot first so you can go back.

## Data

Nothing in this plugin runs on your machine. Connecting sends you to Tabularia's sign-in page, and Antigravity keeps the token it gets back.

The server at `mcp.tabularia.app` sees only the account you sign in with. It reads that account's manuscripts and writes the drafts, comments, and edits you request, and it reaches outside Tabularia only to fetch a picture you asked for from Wikimedia Commons, Unsplash, or Flickr. Tabularia never trains on your writing. Google's own terms for Antigravity cover what happens to your agent sessions. The [privacy policy](https://tabularia.app/privacy) has the details.
