# Safe actions: spec for the prototype and dev

Companion to the clickable prototype in [prototype/](prototype/index.html). Source audit: [confirmation-audit.md](confirmation-audit.md). Directions explored: [01-directions.html](prototype/01-directions.html). Code references are webui `main` at [aeda4e3](https://github.com/saleshandy/saleshandy-webui/tree/aeda4e3654fd76c54725fd676463c3694a35eed3) unless stated.


## Decisions

| Date | Layer | In | Out |
|---|---|---|---|
| 8 Dec 2026 | **R**, dialog design (supersedes the F anatomy and typing lines below) | One shell for every proposed dialog: no header band, no close X, no dividers. Icon of the control the user pressed. Red only for what can't be undone; a delete with the 10-second undo is blue. Typing only on production's four deletes (sequence, subsequence, step, variant). Footer states the stake: "Can't be undone" or "N credits short". Credit dialogs show cost rows and Total credits, no balance. A schedule in use is blocked before the click | Rule A/B toggle, typing on other red dialogs, "already ... are skipped" lines, balance lines, partial reveal or run, billing slot removal (covered by the email account disconnect/delete work) |
| 22 Oct 2026 | Before the click | **A** selection states its real scope, **B** risky actions get words and distance, **C** one explained "Change status" menu | |
| 22 Oct 2026 | At the click | **F** impact dialog on every risky action, from one item to 25,000 | Tiered rule, plain dialog. Replaced by R: "every red F dialog also asks the user to type the action's verb" (23 Oct) |
| 22 Oct 2026 | After the click | **H** 10-second undo, backed by a delayed, cancellable job | 30-day restore, activity record |
| 22 Oct 2026 | Guard the account | **K** prove it is you, **L** total cost before any spend, **M** plan changes name what stops | M replaced by R: slot removal and downgrade are out of this project |
| 19 Nov 2026 | Sequence > Prospects (engineering review) | Icon-only bar in a fixed order; short dialogs (see [Sequence > Prospects dialogs](#sequence--prospects-dialogs)) | Change status menu, breakdown, count in the title, routine undo line |

Everything below states the required outcome. How it is built is dev's call.

## A. Selection says its real scope

The banner above a bulk table must always say how much is selected **relative to everything**, so the user knows the blast radius before clicking.

| State | Banner copy |
|---|---|
| Part of one page | "**7 of 2,340** prospects selected." Links: "Select all 2,340", "Clear selection" |
| Whole page, more exist | "**All 25 on this page** are selected." Links: "Select all 2,340 prospects", "Clear selection" |
| Everything (by header checkbox when it all fits on one page, or by "Select all") | "**All 7 prospects in this sequence** are selected." Link: "Clear selection" |
| Everything, filters or a tab applied | "**All 312 prospects matching your filters** are selected." Link: "Clear selection" |
| Over the 25,000 cap | "**First 25,000 of 31,200** prospects are selected. You can act on up to 25,000 at a time." Link: "Clear selection" |

Today the banner says "7 Prospects are selected." and hides "Select all" when the page already holds everyone ([banner L77-113](https://github.com/saleshandy/saleshandy-webui/blob/aeda4e3654fd76c54725fd676463c3694a35eed3/src/components/prospect/helpers/prospect-selected-row-info-banner.tsx#L77-L113)), which is exactly how the reported customer emptied a sequence without knowing it.

Applies to every table with bulk select: Sequence > Prospects, CRM prospects, email accounts, Unified Inbox, Tasks, Lead Finder. Noun changes per table ("conversations", "tasks", "email accounts", "leads").

## B. Risky actions get words and distance

| Rule | Detail |
|---|---|
| Labels | Every bulk action shows a text label when the bar has room. Icon-only is allowed for safe actions only, with a tooltip. Exception: Sequence > Prospects is icon-only throughout, risky icons red at the end |
| Distance | Risky actions sit at the right end of the bar, after a divider |
| Count | The risky button is a plain verb ("Remove", "Delete") with no number (23 Oct 2026). The count lives in the selection banner; a dialog title never carries it, the primary button only where it helps ("Reveal 10 leads") |
| Colour | Red text only when data is lost: delete, remove with history, unsubscribe. Nothing else on the bar is red |
| Icon | A remove action never uses an X (X means close or clear). Use the trash or user-minus icon |
| Width | When the bar runs out of room, safe actions collapse into "More". Risky actions never hide in "More" |

## C. One "Change status" menu that explains

**Not used on Sequence > Prospects** (19 Nov 2026): that bar keeps each action as its own icon, in this order: Tags | Add to sequence, Pause, Resume | Mark as replied, Mark as finished | Unsubscribe, Remove. The menu below stays the pattern for other bars with several status actions.

| Order | Option | One-line description | Then |
|---|---|---|---|
| 1 | Pause | Stops sending until you resume | F dialog (blue), with pause duration picker kept from today |
| 2 | Resume | Picks up from their current step | F dialog (blue) |
| divider | | | |
| 3 | Mark as replied | Stops the sequence for them | F dialog (blue) |
| 4 | Mark as finished | Stops the sequence for them | F dialog (blue) |
| 5 | Unsubscribe | Never email them again, from any sequence | F dialog (red, no undo) |

Options that do not apply to the selection are disabled with the reason ("All selected prospects are already paused").


## F. Impact dialog (design R)

One dialog shape for every risky action. Built once, used everywhere.

| Part | Rule | Example |
|---|---|---|
| Shell | 440px, no header band, no close X, no dividers. Esc and clicking outside cancel | |
| Icon | The icon of the control the user pressed, 20px. Grey; red on a red dialog. No pressed icon (spend, password, blocked): no icon | Trash on "Delete" |
| Title | The action's name, sentence case, no question mark, no count, no item name | "Delete step", "Reveal emails and phones" |
| Body | One or two plain sentences with the facts a user needs to decide. A ledger (rows) only for spends. Never list selected item names. No "already ... are skipped" line. No "can't be undone" sentence and no undo sentence (the footer and the toast say it). Keep the way back where users need it ("To email them again, add them to the sequence again.") | "818 prospects stop getting emails. Steps, stats and their 3 subsequences are deleted." |
| Buttons | Cancel and the action's verb, never "Yes" or "OK". A count on the button only where it helps | "Delete", "Reveal 10 leads" |
| Colour | Red only for what can't be undone. Blue for everything else, including deletes that have the 10-second undo | |
| Footer | Stake on the left, level with the buttons: "Can't be undone" on every red dialog; "N credits short" in red; picker counts such as "0 of 3 picked". Blue dialogs show none | |
| Typing | Only production's four deletes: sequence, subsequence, step, variant. "Type **delete** to confirm". No other dialog types | |
| Focus | Confirm and spend: primary. Red: Cancel. Typed or password: the field. Blocked: Close. Focus returns to the opener on every close path | |

States every dialog must cover:

| State | Behaviour |
|---|---|
| Counting | Dialog opens at once with title; counts show a placeholder; primary stays enabled |
| Counts fail to load | "We couldn't load the details. You can still continue." Action still allowed |
| Submitting | Primary shows a spinner and its label, width held, further clicks ignored; Cancel and fields disabled |
| Action fails | One plain sentence last in the body that fits an enabled button ("We couldn't delete these sequences. Try again.") |
| Selection is everything | Body adds "This leaves the sequence empty." where it applies |
| Disabled primary | Blue keeps production's look. A locked red primary is grey (#E5E7EB fill, #9CA3AF text) |

### Sequence > Prospects dialogs

Same shell. Title = the action name with its bar icon. Body = what happens, then the way back where there is one. No count, breakdown, skipped line, typed field or "can't be undone" sentence. Buttons: Cancel and the action's name. Red dialogs open on Cancel.

| Action | Colour, footer | Body | Undo |
|---|---|---|---|
| Remove from sequence | Red, trash. "Can't be undone" | "Selected prospects stop getting emails from this sequence and their progress is deleted." Whole sequence selected adds "This leaves the sequence empty." Then "To email them again, add them to the sequence again." | None |
| Unsubscribe | Red, ban. "Can't be undone" | "Selected prospects won't get emails from any sequence again." Then "To email them again, remove them from the sequence and add them again." | None |
| Mark as replied | Blue | "The sequence stops for selected prospects." | 10 s |
| Mark as finished | Blue. "Can't be undone" (no data lost, no undo) | "The sequence stops for selected prospects." Then "To bring them back, remove them from the sequence and add them again." | None |
| Pause | Blue | "Emails to selected prospects stop until the pause ends or you resume them." Today's duration picker kept | None |
| Resume | Blue | "Selected prospects continue from their current step." | None |

## H. 10-second undo

| Rule | Detail |
|---|---|
| What the user sees | Rows leave the table at once. A toast at the bottom: "Deleted 4 prospects" with **Undo** and a 10-second ring. The dialog does not mention it |
| Hover | The timer pauses while the pointer is on the toast |
| Undo | Rows come back exactly as they were (same position, status and selection cleared). Toast: "Undone. 4 prospects are back" |
| Expiry | After 10 seconds the toast closes and the action is final |
| Leaving the page | The action still completes after 10 seconds. Undo is not offered elsewhere |
| Two actions in a row | The second toast replaces the first; the first commits immediately |
| Required backend outcome | The real change starts only after 10 seconds and can be cancelled before then. Several of these actions already run as background jobs ("Estimated time: 30 minutes"), which makes the delay a scheduling change, not a rewrite |

Which actions have it. An undoable delete is blue, with no footer line.

| Has the 10-second undo | Surface rows |
|---|---|
| Bulk pause or resume | Sequence list (5) |
| Mark as replied | Sequence > Prospects (3) |
| Delete conversations, assign outcome | Unified Inbox (8, 10) |
| Skip tasks | Tasks (11) |
| Delete prospects, remove tags | CRM prospects (12, 14) |
| Pause, remove tags | Email accounts (19, 20) |
| Remove from list | Lead Finder (23) |

No undo, so the footer says "Can't be undone" where data is lost: spends, security switches, account deletion, delete or disconnect of email accounts and integrations (side effects outside Saleshandy happen at once), Remove from sequence (progress is deleted), Unsubscribe on every surface (a prospect is shared, so a resubscribe can't be told from the recipient's own unsubscribe), and Mark as finished (undoing would send the remaining steps).

## K. Prove it is you

| Trigger | Dialog | Then |
|---|---|---|
| Turn off "Require email OTP" | Blue, no icon. Title "Turn off email codes". "All 12 users will sign in with just their password." Current password field with focus; Google or Microsoft users re-validate with their provider. Button "Turn off" | Toast "Email codes are off for all 12 users" |
| Turn off "Login with SSO" | Same shape | Same |
| Turn on "Allow team members to export" | Same shape | Same |
| Turn on "Send Integration/Webhook events for entire account" | Blue, no password. Members whose events start sending and the duplication warning from today's tooltip. Button "Send events" | |
| Delete account, Google or Microsoft users | Red, no typing, "Can't be undone". What is erased with counts, then provider re-validation in the same dialog; Delete account stays disabled until the provider confirms | |

Turning OTP or SSO on, or export off, stays one click. The password check already exists in the delete-account flow for password users ([delete-account L101-190](https://github.com/saleshandy/saleshandy-webui/blob/aeda4e3654fd76c54725fd676463c3694a35eed3/src/components/settings/components/my-profile/components/delete-account-modal/delete-email-modal-flow/delete-account.tsx#L101-L190)).

## L. Total cost before any spend

| Part | Rule |
|---|---|
| Title | What is bought: "Reveal emails and phones", "Verify emails" |
| Cost | One cost: one sentence ("This uses 1,200 credits."; an estimate says "about"). Mixed costs: one row per type with its credits, then "Total credits" last. No count × rate, no balance line ("You have ...", "... left after this" are gone) |
| Not enough | Footer shows "N credits short" in red. The primary becomes "Buy credits". No partial reveal or run |
| Primary | Verb, with a count where it helps: "Reveal 10 leads", "Verify 1,200 emails" |

## M. Plan changes

Billing slot removal, seat removal and plan downgrade are out of this project. The email account disconnect/delete work covers them.
## Surfaces

Every P1 and P2 row of the audit, mapped to the prototype's Dev notes. "Dialog" gives the title, colour and the facts in the body; dev confirms each count can be served.

| # | Surface | Action | Patterns | Dialog | Undo | Prototype page |
|---|---|---|---|---|---|---|
| 1 | Sequence > Prospects | Remove from sequence | A B F | Red, "Can't be undone". Short dialog above; whole sequence selected adds "This leaves the sequence empty." | No | sequence-prospects.html |
| 2 | Sequence > Prospects | Unsubscribe | A B F | Red, "Can't be undone". Short dialog above | No | sequence-prospects.html |
| 3 | Sequence > Prospects | Mark as replied, Mark as finished | A F | Blue. Finished also shows "Can't be undone" | Replied 10 s; finished none | sequence-prospects.html |
| 4 | Sequence > Prospects | Pause, Resume | A F | Blue. Pause keeps today's duration picker | No | sequence-prospects.html |
| 5 | Sequence list | Bulk pause / resume (up to 100), row switch | A B F H | Blue. "Pause sequences": "Emails stop until you resume them." plus unticked "Pause their N subsequences too". "Resume sequences": "Emails start again where they stopped."; one that can't resume (email account disconnected) is named and stays paused | Yes | sequence-list.html |
| 6 | Sequence > Steps | Delete step | F | Red, "Delete step". Prospects on the step and where they go next, then variants (only when more than 1), content and stats deleted. Typed "delete" (production). "Can't be undone" | No | sequence-steps.html |
| 7 | Sequence > Settings | Remove email account from sequence | F | Red, "Remove email account", no typing. Account named; prospects' next emails and follow-ups that move to other accounts, or that the sequence pauses; reply and bounce tracking for emails already sent may stop. "Can't be undone" | No | sequence-steps.html |
| 8 | Unified Inbox | Bulk delete conversation | A B F H | Blue, "Delete conversations". Emails stay in your mailbox and leave Saleshandy; counts from active-sequence prospects, unread replies, scheduled replies or drafts | Yes | unified-inbox.html |
| 9 | Unified Inbox | Bulk unsubscribe | A B F | Red, "Unsubscribe prospects". Prospects in active sequences, and in other sequences. "Can't be undone" | No | unified-inbox.html |
| 10 | Unified Inbox | Bulk assign outcome | A F H | Blue, "Assign outcome". Picker first; then one sentence: how many have a different outcome (replaced) and how many already have the pick | Yes | unified-inbox.html |
| 11 | Tasks | Bulk skip | A B F H | Blue, "Skip tasks". Each prospect moves on to their next step; prospects whose task is the last step finish it | Yes | tasks.html |
| 12 | CRM prospects | Bulk delete | A B F H | Blue, "Delete prospects". "Their activity, replies and notes are deleted." Older-plan upsell stays as one muted line | Yes | crm-prospects.html |
| 13 | CRM prospects | Bulk unsubscribe | A B F | Red, "Unsubscribe prospects". "They won't get emails from any sequence again." "Can't be undone" | No | crm-prospects.html |
| 14 | CRM prospects | Remove tags | A F H | Blue, "Remove tags". Tags come off the prospects and stay in your account | Yes | crm-prospects.html |
| 15 | CRM > Import CSV | Update All Fields / Overwrite | F | Red, "Update existing prospects" or "Overwrite existing prospects", no typing. Existing prospects that change, values cleared by blank cells (both options: [edge L2890-2903](https://github.com/saleshandy/saleshandy-edge/blob/4617c54245290552db5483f112542b98d6901fc9/src/contacts/services/contacts-import.service.ts#L2890-L2903)), new prospects added. "Can't be undone" | No | csv-import.html |
| 16 | CRM > AI column | Run (new column), run on existing column | L F | New: blue, "Run AI column", credits sentence. Existing: red, "Replace AI column values", values replaced and empty rows filled, credits. Short: "N credits short", "Buy credits" | No | crm-prospects.html |
| 17 | Email accounts | Bulk delete / disconnect (up to 25,000) | A B F | "Delete email accounts" red, "Disconnect email accounts" blue. Sequences that pause (named), sequences that keep sending; Delete adds warm-up stops. No count in the title | No | email-accounts.html |
| 18 | Email accounts | Single delete / disconnect | F | Same, for one account; sequences that pause are named | No | email-accounts.html |
| 19 | Email accounts | Status switch to Pause | F H | Blue, "Pause email account". Names the account: "<email> stops sending until you activate it again." Sequences that pause or keep sending | Yes | email-accounts.html |
| 20 | Email accounts | Remove tags | A F H | Blue, "Remove tags". Picker of tags on the selection; footer "0 of 3 picked" | Yes | email-accounts.html |
| 21 | Lead Finder | Bulk reveal email / phone | A L | "Reveal emails and phones" ("Reveal work emails" alone). Cost rows, Total credits, optional tag field. Button "Reveal 10 leads". Short: "N credits short", "Buy credits" | No | lead-finder.html |
| 22 | Lead Finder | Save to list, Add to sequence with reveal | L | "Save to list", "Add to sequence". Same cost rows and short footer; the list or sequence named | No | lead-finder.html |
| 23 | Lead Finder | Remove from list | A F H | Blue, "Remove from list". Names the list, leads stay in Saved, how many are in other lists | Yes | lead-finder.html |
| 24 | Lead Finder | Delete saved filter | F | Red, "Delete saved filter", no typing. Filter named. "Can't be undone" | No | lead-finder.html |
| 25 | Email Verifier | Verify | L | "Verify emails". "This uses 1,200 credits." Button "Verify 1,200 emails". Short: "Buy credits" | No | lead-finder.html |
| 26 | Settings > Users | Delete user | F | Red, "Delete user". Sequences (active), prospects and email accounts they own and what happens to them. "Can't be undone" | No | settings.html |
| 27 | Settings > Users | Change role (incl. Owner) | F | "Change role": old role, new role, what they gain or lose. Owner transfer is red. Blocked if it leaves no admin | No | settings.html |
| 28 | Settings > Custom fields | Delete field | F | Red, "Delete custom field". Prospects holding a value, templates and steps using it | No | settings.html |
| 29 | Settings > Schedules | Delete schedule | F | In use: blocked before the click. Delete is disabled with "In use by N sequences. Move them to another schedule first." and a tooltip with the names. Not in use: red "Delete schedule" | No | settings.html |
| 30 | Settings > Custom domain | Delete tracking domain | F | Red, "Delete tracking domain". Email accounts and active sequences using it | No | settings.html |
| 31 | Settings > Integrations | CRM disconnect; HeyReach or Aimfox disconnect | F | CRM blue, "Disconnect HubSpot": workflows that stop, imported prospects stay. LinkedIn tool red: sequences and prospects waiting on it | No | settings.html |
| 32 | Agency clients | Reset password | F | Red, "Reset password". Client named; the new password is emailed to the agency user | No | settings.html |
| 33 | Admin settings | MFA off, SSO off, export on | K | See K. "Turn off email codes" | No | admin-billing.html |
| 34 | Admin settings | Account-wide integration events | F | Blue, "Send events", no password | No | admin-billing.html |
| 35 | Profile | Delete account (Google/Microsoft users) | F K | See K | No | admin-billing.html |
| 36 | Billing | Remove slots / seats, downgrade | Out of scope | Covered by the email account disconnect/delete work | | |
| 37 | Sequence list | Delete sequences (bulk up to 100, and the row menu) | B F | Red, "Delete sequences" / "Delete sequence". "818 prospects stop getting emails. Steps, stats and their 3 subsequences are deleted." Typed "delete" (production). "Can't be undone" | No | sequence-list.html |

## Backend asks

| Ask | Needed by | Why it earns its place |
|---|---|---|
| Counts before the dialog opens | F, rows 6-9, 17-18, 26-31 | The knock-on (replied prospects, paused sequences, wiped values) is what users miss; the client cannot compute it for "select all" |
| Delay bulk changes 10 seconds and allow cancel | H, rows marked Yes | Replaces a second safety step on the most frequent destructive actions; several already run as background jobs |
| Re-check identity for admin switches | K, row 33 | Security switches for every user; the check exists for account deletion |

## Not in scope

Restore after the 10 seconds, an activity record, new typing on any dialog, billing slot removal and plan downgrade (covered by the email account disconnect/delete work), the separate bugs listed in the audit, Lead Finder v1 (`/leads`), Dialer, public API.

## Counter-case

| You will hear | Answer |
|---|---|
| "A dialog on every action is fatigue" | Every dialog says something specific (counts, names, knock-on); generic "Are you sure?" is what trains click-through. Undo means most people never need to read it twice |
| "Undo alone would not have saved the reported customer" | True: they noticed after 4 minutes. A, B and F are what would have stopped the click. Restore stays out of scope by decision |
| "Counts cost a backend call per dialog" | Only for bulk; single-item dialogs need no lookup |
| "Red dialogs without typing are too easy to click through" | Red dialogs open on Cancel and say "Can't be undone" beside the buttons. Typing stays only on production's four deletes; the rest stay one deliberate click |
