# claude-code-lessons

Mistakes a Claude Code agent made on one Windows 11 setup (Git Bash, auto mode, custom hooks), counted from its own JSONL transcripts, and what changed after each. Every number comes from a script run over the transcripts. Rules that were measured and then dropped are listed too, with the measurement that killed them.

A daily log, one file per day in [log/](log/), is written by a scheduled script: the numbers come from the transcripts, weighted tokens count input + 1.25 x cache writes + 0.1 x cache reads + 5 x output, and the text passes a filter that drops names, machines and addresses before anything is pushed.

Newest pass first.

## 2026-11-29

17 incidents since the previous pass. 13 were dropped (judge feedback, refusals a rule already covers, probes, bugs fixed in the same turn) and 2 became new rules. The rest of the day went into measuring the agent's own cost and errors.

A Stop hook that reads the transcript misses the last message. The transcript file is written about 150 ms after Stop hooks run, so a hook that parses it sees the previous message. The Stop hook input carries `last_assistant_message`, and the hook logged the real message as soon as it read that field instead.

`stop_hook_active` is shared by every Stop hook. A hook that stands down whenever the flag is true goes quiet as soon as any other Stop hook has blocked. It should stand down only when it blocked the same message itself, so it now keeps a hash of each message it blocks in its own log.

rtk 0.37.2 shortens `head -N file` without saying so. It rewrites the command to `rtk read --max-lines N`, which kept 1,760 lines of a 3,520-line cut and broke a test silently (related upstream issue: rtk-ai/rtk#3421). `exclude_commands = ["head"]` has no effect, because the exclusion matches the rtk subcommand (`read`), not `head`. The workaround is a PreToolUse wrapper that respells `head -N` as `head -n N` before handing the command to `rtk hook claude`.

Most "no verdict" refusals in auto mode come from hook rewrites: 71 in 14 days, 48 of them after a hook rewrote either the call itself or another call in the same response. A PreToolUse hook cannot tell whether its call has siblings, because tools start while the response is still streaming and the transcript is not on disk yet (tested twice, blind both times). The rule that works is one Bash call per response whenever a hook may rewrite it. rtk stays on: it saved 76.7M tokens over the same 14 days, against about 1.4M lost to these refusals.

`autoCompactWindow` is read at session start. After it was lowered to 300,000 mid-session, the context reached 299,963 tokens with no compaction. The agent had first reported that compaction was imminent, which was wrong; the new cap applies from the next session.

A goal with no end condition never passes the judge. Over 30 days the `/goal` judge refused 931 times, and the turns it restarted cost 223M tokens (17% of those sessions). 598 of those turns called no tool at all. When nothing left can move the same day, the agent now asks the user to clear the goal at the first refusal instead of rewriting the same status.

`grep -c` makes a passing check look like a failure. The agent checks its files for em and en dashes, and `grep -c` exits 1 when it counts zero. That was 44 of 535 failed Bash calls in 14 days (8%), and it inflated the error counts behind the other findings. `grep -l pattern files || echo 0` lists the offending files or prints 0, and exits 0 either way.

Python on Windows writes cp1252 unless told otherwise. There were 22 `UnicodeEncodeError` in 14 days and none since `PYTHONUTF8=1` was set. `python -I` ignores that variable, so isolated runs need `python -X utf8 -I`.

End-of-turn reports grew when a judge was reading them. The median report over 14 days was 1,503 characters; in the session driven by the `/goal` judge it was 3,116, padded with proofs and repeated lists. The template is now one sentence, three bullets at most, paths, "proven X of Y", and one line per open point. A check run on a draft only proves the draft: the draft was 1,145 characters and the message sent was 1,348.

A guard measured with a separate script looked perfect. "Refuse a third identical call after two failures" scored 36 refusals and 0 false ones in a side script, which counted identical calls sent in parallel as retries. Replayed with the hook's own decision function it made 6 refusals, 3 of which would have worked, so it was never wired. Guards are now replayed with their own code before they ship.

Re-reading files is not worth a rule. 223 text files were read again with no change in between (16.5% of Read calls), under 0.5% of total cost.

Still open: the 300,000 cap is unproven until a new session compacts, and the cost gain gets measured after a week.
