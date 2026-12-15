# Repo as the single source of truth (Notion as an editable mirror)

```
local ──git push──▶ GitHub repo (SSOT) ──push job──▶ Notion page (properties + body)
                         ▲
                         └── pull job (every 30 min · Notion webhook · by hand) ◀── a person edits in Notion
```

- Every post is a bundle: `content/posts/<folder>/index.md` plus its images. Folder names are ASCII only, by
  the one rule in `bundle.ascii_folder`: an ASCII Notion Slug as it is, else `post-<YYYYMMDD>-<Notion id 8>`. A
  post whose public URL is not ASCII keeps it with front matter `url:`. The engine never creates bundles from
  Notion; anything that does must use this rule. The public URL (`url:`, else `slug:`, else the folder) never
  changes.
- **push** (`python -m src.ssot push`): for every bundle changed by a push, rewrite its Notion page —
  properties (Name, Slug, Date, Description, Tags, Category, isPublished = not draft, Source = hugo,
  skipRendering = on) and the whole body. Bundle images appear in Notion as `https://<site>/posts/<slug>/<file>`.
  The front matter `cover.image` becomes the page cover.
  - A link the post writes site-relative reaches Notion as an absolute URL: `/posts/x/` becomes
    `https://<site>/posts/x/`, a bare fragment `#note` becomes the page's own URL plus the fragment, `other/`
    resolves under the page. Notion refuses a relative link with `400 Content creation Failed`, and the response
    carries no reason at all, so the conversion happens here instead of in the API.
  - Text that would be one rich text item over 2000 characters (a long fenced code block, say) goes up as several
    items: Notion refuses the whole append otherwise, and the post never reaches its page.
- **pull** (`python -m src.ssot pull`): for every repo page edited by a person after its last sync, render the
  body back to Markdown. Notion *file* images are downloaded into the bundle (their URLs expire in an hour).
  External images that point back at the bundle become relative paths again. Title, Description and Tags
  come back too; other front matter stays byte for byte. A link that points at the site becomes root-relative
  again (`/posts/x/`), and a link on the page itself keeps just its fragment (`#note`).
  - The page cover comes back too. A Notion *file* cover is downloaded as `cover-<content sha8>.<ext>`, so the
    same picture always gets the same name. Our own bundle URL maps back to the bundle file. Any other https
    cover is kept as its URL: Hugo takes an absolute cover, and pull never fetches third-party pictures.
    An http cover is ignored (mixed content).
  - The repo copy is untouched since the last sync: one commit on the base branch, then the deploy workflow
    starts.
  - The repo copy changed too: branch `sync/notion-<slug>-<Notion edit time>` and a PR. Nothing is
    overwritten, and main is not touched. The branch starts at the commit whose bundle matches the last
    agreed hash, so merging the PR is a real three-way merge of the two edits.
  - Every Notion → repo commit carries the trailer `Notion-Edit: <page id> <edit time>`. A merge, a rebase or a
    squash merge all keep it.

## How ping-pong and duplicates are prevented

| guard | where | what it stops |
|---|---|---|
| `SyncHash` property: `sha256:<bundle hash> <UTC time>` | written last by every push and pull | push skips a page whose hash already matches. A pulled edit is not pushed back. |
| last editor is a bot ⇒ skip | `human_edit_since_sync` | every engine write ends with the integration as last editor, so pull never reads our own writes |
| the page's last edit is in the same minute as the `SyncHash` stamp, or earlier ⇒ skip | `human_edit_since_sync` | the stamp is the engine's own last write, so a page edited in that minute carries only our write. Notion rounds `last_edited_time` down to the minute; a person editing later is always a later minute |
| the page renders to exactly what push would write for the repo copy ⇒ `none`, and the repo hash is stamped as agreed | `plan_pull` / `engine_markdown` | nothing a person typed is waiting, even when the clock or the editor says otherwise (a Notion automation, an integration that reads back as a person). Both sides go through the same md → blocks → md renderer, so the loss of a page we wrote cancels out instead of looking like an edit |
| push never overwrites an unsynced Notion edit: open `sync/notion-<slug>-*` PR, or a person edit whose `Notion-Edit` trailer is not in the bundle's history yet ⇒ push `skip` | `push` | Notion keeps the person's edit while its conflict PR is open. Opening the PR never touches SyncHash. |
| deterministic PR branch name; branch already on the remote ⇒ pull `skip`; trailer already merged ⇒ pull `skip` | `plan_pull` | the same Notion edit never opens a second PR, even after the merged branch is deleted |
| Notion page found by `notion_id` (front matter), then by `Slug`; two pages with one slug ⇒ stop | `find_page` | the same post never gets two pages |
| commit and git push first, SyncHash after | `apply_pull` | a failed git push leaves Notion "not synced", so the edit is retried and never lost |

Notion rounds `last_edited_time` down to the minute. A page whose last edit is in the same minute as its
`SyncHash` stamp (or earlier) is treated as the engine's own write, not a person's: the stamp is the last call a
push makes, so a person's later edit always lands in a later minute. Without that rule a pull run planned to
commit 11 pages the engine had just created (2026-12-15): their last editor did not read as our bot, and the
rendered Notion text of a page we wrote is not always the repo text (tables, shortcodes), so those commits would
have replaced published posts. The window this leaves is a person editing in the very minute a sync finishes:
that edit waits until the page is touched again.

A second guard does not look at the clock at all: when the page renders to exactly what push writes for the repo
copy, there is nothing to bring back, and the repo hash is stamped as the agreed version so push leaves the page
alone. That covers a Notion automation, or an integration whose writes read back as a person, moving
`last_edited_time` without changing what the post says.

Known limits:
- Another integration (a Notion automation, another bot) editing a page after a person hides that person's
  edit, because bot edits are skipped.
- A conflict PR closed without merging leaves that bundle's push skipped while the Notion page keeps the
  edit. To release it, either:
  - edit the page in Notion again, to the repo text, so pull finds nothing new; or
  - merge the PR.
- Round trip covers paragraphs (line breaks kept), `#`–`###` headings, `-`/`1.` lists, fenced code,
  quotes, `---`, `![alt](src)` images, and `**bold** *italic* ~~strike~~ \`code\` [links](url)`.
  Deeper headings, nested lists and Markdown tables come back flattened.
- A link with a scheme (`https:`, `mailto:`, `tel:`) is left exactly as written. A bare relative path (`other/`)
  is the one target that does not come back unchanged: it resolves under the page, so it returns as
  `/posts/<slug>/other/`.

**Test hook**: agents edit Notion through the same integration the engine uses, so their edits count as bot
edits and are skipped. `pull --page-id <one test page> --assume-person-edit` (workflow_dispatch input
`assume_person`) counts that one page's last edit as a person's. It refuses to run without `--page-id`, and
cron and the webhook never set it.

**Write safety (BLOG-017 addenda 8–9)**: before a push rewrites a page it compares what is on Notion with what it
would write.
- Block kinds are counted recursively, and mentions in rich text and table cells are counted too.
- Structure is compared as well: each block's depth and the kind of its parent.
- If anything would drop, the page is skipped (`lossy …`).
- A body the API would refuse is skipped before anything is deleted (`invalid …`): nesting deeper than two levels
  in one request, an empty column, a column list with one column, more than 100 items in one array, a rich text
  link that is not absolute.
- The old body is read and kept in memory first. A rich text item over 2000 characters in it (an old page's code
  block) is split into items Notion accepts when it has to be put back, so such a page can still be written at
  all. If adding the new body still fails, whatever was added is removed and the old body is put back. A
  Notion-hosted file comes back as a link to its signed URL.

## Setup

1. Notion DB: needs a `SyncHash` column of type rich_text. Run once with `--add-sync-column`. That adds
   only this column and never removes or renames any.
2. Secrets: `NOTION_TOKEN` (an integration with edit access to the DB) and `NOTION_DATABASE_ID_POSTS`.
3. Copy `examples/workflows/repo-ssot-sync.yml` and set `BASE_BRANCH`, `SSOT_SITE` and `DEPLOY_WORKFLOW`.
   Optionally set the repo variable `SSOT_ONLY=a,b` to sync only those slugs.
4. How often: the `cron:` line is the one place. `*/30 * * * *` is 30 minutes; `0 * * * *` is hourly.
5. Webhook (instant): a small relay verifies the Notion webhook signature, then calls
   `POST /repos/<owner>/<repo>/dispatches` with
   `{"event_type": "notion-changed", "client_payload": {"page_id": "<id>"}}`.
   Without `page_id`, every page is checked.
6. GitHub runs `schedule`, `repository_dispatch` and `workflow_dispatch` only from the default branch's copy of
   the workflow. On any other branch only `push` fires. A commit message containing `[ssot-pull]` runs the
   pull job there.

## For AI agents writing posts

1. `git pull` (the repo is the truth; Notion edits arrive as commits from `github-actions[bot]`).
2. Write `content/posts/<slug>/index.md` with front matter `title`, `date`, `slug`, `description`, `tags`
   and `draft`, plus images in the same folder (`![설명](cover.jpg)`, `cover.image: cover.jpg`).
3. Preview and check locally before pushing:
   - `hugo server -D`
   - Every image loads (naturalWidth > 0).
   - No broken links.
   - Every URL is https.
4. `git push`. Deploy and the Notion page update follow; nothing else to run.
5. Never rename a bundle folder or change `slug:`, because the URL and the Notion link depend on it.

When someone fixes a post in Notion in a hurry:
- Within 30 minutes (or right away through the webhook), a commit `sync(notion): <slug> <- Notion edit …`
  lands on main and deploys. Pull before your next edit.
- If you also changed that post in the meantime, a PR `sync(notion): <slug> — Notion and repo both changed`
  appears. Resolve it like any merge conflict: the branch holds the Notion version. Merging pushes the result
  back to Notion.

## Turning it off

- Revert the commit that added `.github/workflows/repo-ssot-sync.yml`:
  `git revert <sha> && git push`. Notion stays as it is, and the repo keeps every committed post.
- Old flow (Notion as source, hourly import): restore the old workflow's `schedule:` and turn the import back
  on. Pages marked `Source = hugo` / `skipRendering` stay skipped by the importer, so posts already in the repo
  are not imported twice.

## Where the code lives

`adalgu/notion-hugo-dev` is the development origin of this package. `notion-hugo-flow` is the published
copy synced from it. The engine (`src/ssot/`) was written here first (2026-11, BLOG-014). Port it back to
notion-hugo-dev before the next "Sync from dev", or that sync will drop it.
