Repeat the room's work: for a number of rounds, until everyone agrees, until the lead says it's done, or on a timer. Every loop has caps, so none can run forever.

## Set a loop

Use the **Loop** chip in the composer, or `/loop`.

<img src="images/loop.png" width="340" alt="The Loop chip popover with loop kinds and caps">

| Command | What it does |
| --- | --- |
| `/loop` | Shows the current loop |
| `/loop 3` or `/loop rounds 3` | Runs 3 rounds (1 to 50) |
| `/loop consensus` | Repeats until every agent ends with `[AGREE]` |
| `/loop done` | Repeats until the lead ends with `[DONE]` |
| `/loop every 10m <prompt>` | Sends the prompt now and repeats it on a timer |
| `/loop off` or `/loop once` | Back to one pass |

Add `max N` to set the most runs (1 to 50):

```text
/loop consensus max 5
/loop done max 10
/loop every 30m max 8 check the deploy and report anything failing
```

A loop applies to your next message. Stop ends any loop.

## Rounds

In Relay and Parallel, this is how many passes the agents take. In Team mode, it's how many waves of work the lead may hand out.

```text
/mode parallel
/loop 3
Debate whether we should split this package. Respond to each other's points each round.
```

## Until everyone agrees

Each agent is asked to end its reply with `[AGREE]` once it has nothing to add. The loop stops when all of them do.

```text
/loop consensus max 6
Review this migration plan. Keep going until you've all checked each other's objections.
```

## Until the lead is done

The lead is asked to end its reply with `[DONE]` when the task is complete.

```text
/loop done max 10
Get the test suite passing. Fix one failure at a time and rerun the tests.
```

## On a timer

```text
/loop every 15m Summarize new failures in the nightly test log.
```

The duration can use hours, minutes and seconds, such as `90s`, `10m` or `1h30m`. It's rounded to whole minutes, from 1 minute up to 24 hours. Without a prompt, the loop repeats your latest message.

The next run happens only while the room is idle. Timers don't survive a window reload.

## Caps

Every loop stops at whichever cap comes first.

| Cap | Default | Range | Set it with |
| --- | --- | --- | --- |
| Runs | 5 | 1 to 50 | `max N`, or the Loop chip |
| Minutes since the loop started | 60 | 0 to 1440; 0 means no limit | The Loop chip |
| New tokens since the loop started | No limit | 0 to 10,000,000; 0 means no limit | The Loop chip |

`/loop every ...` drops the default time cap when it would end the loop before its run cap.

When a loop stops, the Loop chip's tooltip says why. An agent that can't run doesn't stop a loop: it's skipped and the others continue.

## See also

- [Usage and limits](Usage-and-limits): the separate per-message token limit.
- [Agent protocol](Agent-protocol#markers): how `[AGREE]` and `[DONE]` are read.
