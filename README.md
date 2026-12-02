# Overdue Checkpoint

For review cards more than 60 days overdue, version 0.2.0 gives each answer its own behavior:

- **Easy:** use Anki's original Easy interval immediately.
- **Good:** return in seven days for a check.
- **Hard:** return in three days for a check.
- **Again:** use your deck's normal relearning settings.

## Install and choose your settings

1. Open desktop Anki 25.09.4.
2. Choose Tools > Add-ons > Get Add-ons.
3. Enter **1501454025** and restart Anki.
4. Open Tools > Overdue Checkpoint settings.

If you already installed the add-on through AnkiWeb, choose Check for Updates in the Add-ons window, then restart Anki. Existing settings and checkpoints from version 0.1.0 continue to work; the new Hard delay defaults to three days.

![Settings showing the 60-day overdue threshold, three-day Hard delay, and seven-day Good delay](settings-0.2.0.png)

Keep “Enable overdue checks” selected. “More than this far overdue” controls which review cards qualify. “Hard check after” and “Good check after” control the two delays. All three values are configurable.

## What happens when you review

On the initial qualifying review, Easy keeps Anki's original Easy proposal and skips confirmation. Hard saves Anki's Hard proposal and schedules a check within three days. Good saves Anki's Good proposal and schedules a check within seven days. A native proposal already shorter than that answer's check delay stays unchanged. The answer buttons show the actual intervals.

![A sample overdue card showing Hard in three days, Good in seven days, and Easy at its regular interval](review-checkpoint-0.2.0.png)

When the card returns, recall it before showing the answer and rate it honestly. Good completes a due check; Easy completes it immediately, including during an early review. Completion restores the saved regular interval, or Anki's new proposal if longer. Hard asks for another check within three days while preserving the saved interval.

![A confirmation example with a three-day Hard check and the saved regular interval on Good and Easy](review-confirmation-0.2.0.png)

These screenshots use sample cards. The confirmation screenshot illustrates a saved interval of 240 days, approximately eight months; the two screenshots are separate examples.

Again always uses your deck's normal relearning settings. It also clears the saved long interval, so forgetting the card at the check does not send it back out for eight months.

“Original interval” means Anki's current proposal for the answer you choose, including overdue time. Easy uses Anki's Easy proposal, which can differ from the Good proposal or the card's previous interval. Hard means you remembered with difficulty; use Again when you forgot the answer.

## The eight-month example

Suppose Anki would schedule the first successful review in eight months:

| Review | What happens |
| --- | --- |
| First Good on a qualifying overdue card | The eight-month proposal is saved. The card returns in seven days. |
| Good at the seven-day check; Anki now proposes 18 days | The saved eight-month interval is restored. |
| Good at the seven-day check; Anki now proposes ten months | The new ten-month interval is used. |
| Hard at the check | Another check is scheduled within three days. The saved interval is preserved. |
| Easy on the initial overdue review | Anki's original Easy interval is used immediately. |
| Easy at a pending check | The saved interval is restored, or Anki's new Easy proposal if longer. |
| Again at the seven-day check | The saved interval is cleared. Normal relearning applies. |

The restored interval starts on the day you answer the check. If you pass it on January 8 and restore eight months, that interval is counted from January 8.

## How the interval is calculated

Anki first calculates the next interval for each answer using your normal scheduler. Overdue Checkpoint saves the proposal for the answer you actually choose.

For a due check completed with Good, or any pending check completed with Easy, it uses this rule:

```text
next interval = min(current deck maximum,
                    max(saved regular interval, Anki's new proposal))
```

With SM-2, Anki's new proposal grows from the card's current interval, which is temporarily three or seven days. The saved regular interval provides the floor: if the new proposal is 18 days and the saved interval is eight months, the result is eight months.

With FSRS, Anki calculates its new proposal using the card's review history and memory state, including the short check. FSRS stability, difficulty, and real answer ratings are preserved. The same saved-interval floor then applies. This intentionally can produce a longer interval than FSRS's latest proposal.

Your deck's current maximum interval remains the cap. For example, if the saved interval is eight months but you change the maximum to six months before confirmation, the resumed interval is capped at six months.

## Which cards qualify

Overdue means days since the card's due date, using Anki's study-day boundary. The default threshold is strict: a card exactly 60 days overdue keeps normal scheduling; a card 61 days overdue qualifies. This approximates two months rather than counting calendar months.

This check uses Anki's proposed next interval for the answer you choose, rather than the card's previous interval. A Hard proposal of three days or less stays unchanged; a Good proposal of seven days or less stays unchanged. A short previous interval alone does not exempt a card. Easy always uses its original proposal on the initial overdue review. New and learning cards are unaffected. Filtered decks with rescheduling enabled are supported; preview-only filtered decks keep their normal behavior.

Early Good keeps the original check date. Early Hard requests a check within three days, while keeping an existing check date that is sooner. Easy can complete a check immediately, including when reviewed early. If you miss a check and return late, Good or Easy still completes it; Hard requests another short check.

## Desktop and compatibility

Complete both reviews in desktop Anki with the add-on enabled. Mobile apps and AnkiWeb receive due dates through sync but cannot run this add-on's interval-restoration rule. A review on another client can invalidate the saved checkpoint.

Disabling or removing the add-on leaves existing due dates in place. Subsequent reviews use normal Anki scheduling. Manual rescheduling or bulk FSRS rescheduling can replace a checkpoint date or invalidate its saved interval. Other scheduling add-ons can also affect the result.

Version 0.2.0 was tested on Anki 25.09.4 on macOS with 32 automated tests and native GUI checks under FSRS and SM-2. Other Anki versions, platforms, and combinations with third-party scheduling add-ons have not been tested.

[AnkiWeb listing](https://ankiweb.net/shared/info/1501454025) | [Source archive](overdue-checkpoint-0.2.0-source.zip) | [Report an issue](https://github.com/jsonchen47/anki-overdue-checkpoint/issues)
