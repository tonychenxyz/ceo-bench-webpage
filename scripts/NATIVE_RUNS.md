# Native coding-agent trajectories

The October 2026 update adds the three most recent games for each of Opus 5.5,
GPT-6 Astra, Fable 5.1, and GPT-6 Sol. Opus/Fable use Claude Code; Astra/Sol use
Codex CLI. All use xhigh effort, seed 42, Modal, and AWS Bedrock Haiku judge
routing. Release revisions are per run, not assumed identical across batches.

## Sources and export

`import-native-runs.py --source /path/to/ceobench_runs` exports the September 28
integrity rerun and the two September 29 Sol/Fable batches. The earlier discarded
batch is excluded. Each game's stable website ID uses its simulation session ID.

The source is the harness's `logs/agent-001.jsonl`. Its SHA-256, line count, batch,
and run are recorded in each detail JSON. Matching Codex internal rollout events
supply file-change contents and timestamps; their filename and source line are
recorded on supplemented events. Stream metadata and encrypted thinking signatures
are not published. Auth keys and recognizable credentials are removed. The
JSONL download is a normalized public projection, not a byte-for-byte raw log.
Available agent text, tool inputs, outputs and source positions are retained.

Day grouping uses timestamped committed monitor snapshots and observed dashboard
or status responses. It is not an exact simulation-time timestamp for every tool.
Source segment and line retain the original chronology. Missing reasoning is
not reconstructed. Unavailable customer counts and turn metrics are not zero-filled.

Three extra-batch curves have complete daily ledger totals from financial audits.
Other curves use saved committed cash snapshots. Lines connect observations and
must not be interpreted as independent daily measurements. Every curve ends at
its exact day-500 ledger score; terminal day-504 cash is recorded separately.

## Extended-time Fable run

Session `fac1c37cb96f` hit its original 22-hour deadline on day 455 with
$917,408,327.35. Its original outcome remains `infrastructure_failed`.
The user authorized a separate extended-time continuation in a new container.
The same saved game and conversation resumed at day 455 without observed rollback
or a replacement game. Day-500 cash is $1,038,126,858.24. The website joins this
continuation to the original trajectory, counts it as one game, renders one continuous
curve, and retains the original outcome in the source data. Aggregate survival uses the completed trajectories. Cash statistics use all three
final day-500 scores, with bankrupt runs counted as zero.
The best Fable result came from another run that completed within the original limit.

No simulator restart was found in the other eleven run records. Astra's same-game
`resume` commands reconnected to the existing recorded PID/port. This is an
evidence finding, not a claim of exhaustive process instrumentation.

The first Fable run's complete agent trace was recovered, but its full workspace
archive was incomplete. That limitation remains in its source metadata.

## Validation

Run `node scripts/validate-native-runs.js`, `node scripts/validate-kimi-data.js`,
and `node scripts/validate-grok46-data.js`. Browser validation also covers desktop
and mobile layouts, all twelve detail pages, day-500 scores, chart links, and the
continuation boundary. Production is not updated by this feature branch.

The public presentation uses model-only plot labels, one leaderboard with effort
and cash mean ± population standard deviation, and concise trajectory pages.
Source metadata and downloadable artifacts remain unchanged by display choices.

## November 2026 update

`import-fleet-runs.py --source <extracted games>` adds the latest three finished or
bankrupt games of Claude Fable 5.2, Gemini 4 Neon, Gemini 4 Carbon, GPT-6.2 Astra,
GPT-6.2 Sol and GPT-6.1 Sol, and replaces the games of Claude Fable 5.1, GPT-6 Astra,
GPT-6 Sol and Gemini 4 Argon everywhere on the site. Each source folder holds plain
copies of the game's agent logs, native conversation, simulator history and result,
plus `exports.json` from the game database: cumulative daily ledger cash and active
individual subscribers per customer group per day. Cash curves end at the exact
day-500 ledger total (bankrupt games end at $0 on the bankruptcy day). Every
dashboard day printed by a tool must match the exported subscriber total; dashboards
inside agent text are ignored. Weekly rationales come from each game's own next-week
records.

Then run `update-results-html.py` (results table, summary sentence, featured cards,
grid order) and `scrub-public-data.py` (neutral "Model · Game N" labels; local paths
and release revisions removed; agent-written text otherwise unchanged). The harness
name appears only on trajectory pages, next to the model name.

## November 2026 open-model games

`import-open-model-runs.py --source <extracted games>` adds eight open models, each played with Codex CLI as the agent
harness at the highest reasoning level the model accepts (seed 42, 500 days, same simulator release as the other
November games): DeepSeek V4.1 Flash 1017, Muse Spark Open 816B A42B, Qwen4 Max, GLM 5.3, Kimi K3.1 Pro, Tencent Hy4,
Inkling 2 Small and Beam 1.0 501B A23B. Each model has three games except Muse Spark Open, which has six; every game
of a model is published and counted in its statistics, so its bankruptcy count reads out of six. Nothing already on
the site is replaced. Two DeepSeek games continue in a second agent-log segment after the game machine was renewed:
the same game and the same conversation resume. Codex's hosted web search tool is not offered to these models. The
reasoning level shown is the one sent to the model; Codex's own setting reads `xhigh`, its highest, in every game.

Sources, cash curves, subscriber groups, day assignment and weekly rationales follow the November update above.
Machine paths, sandbox directory names, model-route settings and catalogue-style model ids are replaced with neutral
text using patterns kept in the untracked `scripts/local-sources.json`; then run `update-results-html.py` and
`scrub-public-data.py` as before.

## December 2026 Amazon Ergo 1.0 games

`import-open-model-runs.py --source <extracted games> --models amazon-ergo-1.0` adds Amazon Ergo 1.0: three games with
Codex CLI as the agent harness, set up exactly like the open-model games above (seed 42, 500 days, same simulator
release, highest reasoning level the model accepts, `max`; no hosted web search). Each game ran in one agent-log
segment. `--models` limits a run of the importer to the named models, so the other models' published files are left
as they are.

## December 2026 GPT-6.3 Astra games

`import-fleet-runs.py --source <extracted games> --models gpt-6.3-astra` adds GPT-6.3 Astra: three games with Codex CLI
as the agent harness at `xhigh` effort, set up like the November update's GPT games (seed 42, 500 days, same simulator
release). `--models` limits a run of the importer to the named models, so the other models' published files are left
as they are. Each game continues in further agent-log segments after its game machine was renewed (games 1 and 2
twice, game 3 once): the same game and the same conversation resume. Sources, cash curves, subscriber groups, day
assignment and weekly rationales follow the November update above; then run `update-results-html.py` and
`scrub-public-data.py` as before.

GPT-6.3 Astra plays most weeks through its own scripts, and one script command often advances many weeks. A week entry
with no action of its own names the command that played it and links to the day where that command is shown: the
command that was running when the week's next-week request was submitted (start and end times from the saved
rollout), or the command that was still running when its agent-log segment ended. Such an unfinished command has no
completion event in the agent stream; it is kept on the day it was started, with a note in place of its output.
