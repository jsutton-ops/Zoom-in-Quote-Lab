# Zoom In quote lab

A practice game for AQA GCSE English Language language analysis. Learners zoom in on a single word, work out what it means, what it suggests and why the writer chose it, then build their own analytical sentence and take it to Copilot Chat to improve it.

The repository holds three files:

| File | What it is | Do you edit it? |
|---|---|---|
| `index.html` | The game itself | No |
| `quotes.csv` | The quote bank the game reads every time it opens | Yes, this is the one you update |
| `README.md` | This guide | No |

Everything in this repository is public, so never put learner names, marks or anything personal in the quote bank.

## 1. Set up your GitHub account (once only)

1. Go to github.com and choose **Sign up**. Use any email address you like and follow the steps.
2. Send your GitHub username to James.
3. James will invite you to this repository. You'll get an email from GitHub: open it and choose **Accept invitation**. Until you accept, you won't be able to upload anything.

## 2. Update the quote bank

Always start from the current file so the column headings stay correct. Don't make a new spreadsheet from scratch.

1. In this repository, click **quotes.csv**, then the **Download raw file** button (the downward arrow near the top right of the file view).
2. Open the file in Excel. Each row is **one word** learners can zoom in on. To give a quotation three words, add three rows with exactly the same text in the `quote` column.
3. Fill in the columns using the guide below. Columns marked *optional* can be left blank.
4. Save it with **File › Save As**, choose **CSV UTF-8 (Comma delimited)** as the file type, and keep the name exactly `quotes.csv`. If Excel warns about features being lost, choose **Keep current format**.

### Column guide

| Column | What to put in it |
|---|---|
| `quote_label` *optional* | A short name for the quotation button, such as *The skier* |
| `quote` | The full quotation, written exactly the same on every row for that quotation |
| `word` | The word or phrase to zoom in on. It must appear in the quotation exactly as typed |
| `method` | The writer's method, such as *verb*, *simile*, *colour imagery* |
| `meaning_correct` | The literal meaning |
| `meaning_wrong_1` | A wrong but believable meaning |
| `meaning_wrong_2` *optional* | A second wrong meaning |
| `meaning_hint` *optional* | The hint shown when a learner picks a wrong meaning |
| `connotations_fit` | At least three connotations that fit, separated by commas, all in one cell |
| `connotations_dont_fit` | Connotations that don't fit, separated by commas, all in one cell |
| `reading_strong_1` | A strong interpretation a learner could defend |
| `reading_strong_2` *optional* | A second, different strong interpretation |
| `reading_weak` | A weak or too-literal interpretation |
| `reading_weak_feedback` *optional* | Why the weak reading doesn't work |
| `effect_precise` | A precise comment on the effect on the reader |
| `effect_vague` | A vague comment, such as *It makes the reader want to read on.* |
| `ai_mistake` *optional* | A made-up Copilot answer with a mistake in it for learners to spot. Leave blank to skip this question |
| `ai_mistake_explanation` *optional* | What the mistake is |
| `model_sentence` | A model analytical sentence, shown only after the learner has written their own |

The game shuffles the options itself, so it doesn't matter which column the right answer is in.

## 3. Upload it

1. Go back to the front page of this repository.
2. Choose **Add file › Upload files**.
3. Drag your `quotes.csv` into the box. Because the name matches, it replaces the old one.
4. Scroll down and press **Commit changes**.

The game updates within a couple of minutes. Refresh the page to check.

## If something goes wrong

If a row has a problem, such as a missing column or a word that doesn't appear in its quotation, the game skips just that row and shows a short red note under the quotation saying which row to fix. Everything else keeps working.

GitHub keeps every version you have ever uploaded. If an upload goes wrong, click `quotes.csv`, then **History**, and James can restore an earlier version in a few seconds.
