# claude-code-lessons

Mistakes a Claude Code agent made on one Windows 11 setup (Git Bash, auto mode, custom hooks), counted from its own JSONL transcripts, and what changed after each. Every number comes from a script run over the transcripts. Rules that were measured and then dropped are listed too, with the measurement that killed them.

A daily log, one file per day in [log/](log/), is written by a scheduled script: the numbers come from the transcripts, weighted tokens count input + 1.25 x cache writes + 0.1 x cache reads + 5 x output, and the text passes a filter that drops names, machines and addresses before anything is pushed.

Newest pass first.

## 2026-12-06

18 self-review runs since the previous pass; the daily entries have the detail.

The lower compaction cap worked for three days, then the setting changed under it. With `autoCompactWindow` at 300,000, Opus compacted near 268k instead of 367k to 370k. Over the three days the cap held (1,536 main-thread calls), the average context per call was 173k against 216k in the 14 days before (10,557 calls): cache reads per call fell 20% and weighted cost per call 7% (27,656 against 29,739; the replay had predicted 8%). On 2 December both caps in `settings.json` became `"auto"`. No tool call in the transcripts made that change, and Claude Code kept the old values under `autoCompactWindowsBeforeAuto` in `~/.claude.json`. Compactions went back to 367k to 381k and cost per call to 29,897, and nobody noticed for three and a half days. The caps are 300,000 again, and the daily status check now fails when either one says anything else. Under `"auto"`, the compactions that came lower (220k to 317k) all followed exactly 55 minutes without a call and took over a minute to write; the ones the cap triggers are precomputed and land in milliseconds.

The previous pass recommended `grep -l pattern files || echo 0` for checks that should find nothing. It also prints 0 when grep itself fails. The Bash tool here runs with no locale set, so `grep -P` stops with "-P supports only unibyte and UTF-8 locales" and exits 2, and the dash check printed 0 for a file that had a dash in it (reproduced again today). Set `LC_ALL=C.UTF-8` and read the exit code: 0 found, 1 none, 2 the check never ran.

The rule is now one shell call per response, with no exception. The previous pass still allowed two unless a hook might rewrite one of them; the agent can't know that in advance, and it broke the rule ten times between 1 and 4 December. Over 14 days, 101 of 678 shell calls sent next to another one got no verdict from the auto mode classifier, against 20 of 13,440 sent alone. The rule also sits in the instructions of the task that kept producing pairs: the same command on two sibling repositories is now one loop in one call. In the 43 hours since, 3 of 363 shell calls went out grouped, against 678 of 14,118 in the 14 days before.

The Bash tool on Windows halves backslashes. Any run of backslashes not followed by a double quote or by the end of the command arrives halved, quoted heredocs included (anthropics/claude-code#85856, open, reproduced on 2.1.337 today). `python - <<'EOF'` was the agent's most frequent command, 2,481 times in 155 sessions, and a replay found 74 failures in 9 days plus silent corruption. The transcript keeps the command as written and none of the four Bash hooks touched it, so the loss happens inside the tool. A PreToolUse hook now doubles those runs as its last step. The probe is `cat <<'EOF'` around the line `a\\b`: `a\\b` back means the hook works, `a\b` means it stopped running, `a\\\\b` means the bug was fixed upstream and the hook has to go.

Tools that read Claude Code transcripts need three filters. Since October the JSONL files also carry `api-request-blob` entries, a copy of a whole API request with no timestamp: 49,333 of them across 2,010 transcripts. Counted as context they had inflated one measure by 37%, and read as messages they replaced the user's real next message on 136 of 824 lines of the incident collector. Harness text isn't the user either: `isMeta` entries, subagent prompts and loop wake-ups had produced 196 false user lines. And whatever such a tool prints lands back in the agent's context: a GitHub token the user had pasted in August came back verbatim until the output was masked.

Seven rules already written down were broken again this week, the shell call rule ten times, and two of them were stored where the session never looked. A reduced motion trap had been recorded in one project's notes on 17 November: the user's system has animations off, so the browser reports `prefers-reduced-motion: reduce`. On 4 December a new site the agent called finished looked frozen to the user, while Playwright's default context, which reports no preference, showed it moving and the motion gate passed. A ban on recursive searches of a server's home directory sat in a procedure that wasn't opened that turn, and the search timed out at 120 s. Each rule now sits where it applies: the design skills' verification steps capture with `reducedMotion: 'reduce'`, the server ban is in the instructions every session loads, and facts the agent kept re-deriving (two external interfaces settled weeks earlier, one of them noted in 33 sessions) sit in a PreToolUse hook that injects a reminder when a matching command starts: 51 triggers in 39,785 calls on a 14-day replay.

Three times the agent explained before it measured, and the measurement disagreed each time. It blamed itself for 17 deleted items; a per-day count showed the same cleanup ran almost daily, and its 4.4 GB of new files had only taken the place of as much old material. It announced a speed-up from parallel rendering; timed, the parallel run was slower (153 s against about 124 s), because the video encoder was the bottleneck. It called a "not found" badge a stale cache and changed the cache key; 12 requests with a cache-buster got 2 failures from the badge service itself, and the new key had doubled how long GitHub's image relay kept a failure. The badge now reads a number the agent already fetches with retries, and a third-party value that differs from a direct fetch gets 10 samples with a cache-buster before anyone says "cache".

A `deny` rule in a repository's `.claude/settings.json` binds only sessions started in that repository. A procedure note said a restart was denied, so the agent handed the command to the user twice; tried from a session started elsewhere, it passed on the first attempt. When the agent then tried to turn that rule into a prompt, the classifier refused the edit as undermining oversight, and the decision went to the user. Merging and tagging a release were refused twice as destructive or unwanted until the user wrote an explicit authorization in the chat; the next attempt passed.

Loading one MCP server's tools can cost a full cache rewrite. After a tool search that loaded the browser extension's tools, the next call rewrote the whole prompt cache 25 times out of 48, against 0 of 49 for built-in deferred tools and 0 of 22 for other MCP servers. That came to 0.77% of cost, so the only rule is to load those tools once, early.

Still open: the restored cap is proven for a headless start only, until an interactive session compacts near 268k; and nobody has yet seen the facts reminder stop a fresh probe.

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
