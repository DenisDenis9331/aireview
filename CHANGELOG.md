# Changelog

## 2.3.1

- When Generate times out and another model is available, the router
  quarantines the timed-out model and switches immediately. Generate without
  a fallback and Critique still retry a timeout before quarantine.

## 2.3.0

- The report always shows a `Models: generate — …, critique — …` line with the
  models that answered each stage (without `api_base`, and with `skipped (no
  candidates)` or `disabled` when Critique did not run), replacing the separate
  `Fallback model used:` line.
- Removed multi-key environment variables (`GEMINI_API_KEYS`,
  `OPENAI_API_KEYS`, `ANTHROPIC_API_KEYS`, `OPENROUTER_API_KEYS`): each
  provider takes a single `*_API_KEY`. On daily quota exhaustion or a rate
  limit after one retry, the router moves to the next model in the chain.
- GitHub pull requests: `aireview review https://github.com/owner/repo/pull/42`
  reviews a pull request on github.com or GitHub Enterprise Server, and
  `--post` keeps one updatable conversation comment, as on GitLab. The token
  is `GITHUB_TOKEN`; `GITHUB_API_URL` overrides the API address,
  `GITHUB_REVIEW_AUTHOR` names the comment author for tokens that cannot
  read `/user` (the Actions `GITHUB_TOKEN`: `github-actions[bot]`). A
  **Re-run** counts as a retry in `review_mode: once`; the "moved while
  reviewing" check compares the merge base, so a push to the base branch
  alone does not stop publishing. Files GitHub did not return (it lists at
  most 3000) are counted under "Not reviewed". The README has a GitHub
  Actions workflow. GitLab behaviour and review keys are unchanged.
- In a ranked pool (`rank: not_below_generate`) Critique no longer falls
  back to the model that answered in Generate while a model its chain
  prefers is only quarantined: it waits for that model when the wait plus a
  full request (`llm.timeout`) fits into the time budget, and logs
  `waiting … instead of critiquing with …`. Before, an overload during
  Generate could turn the critique into a self-check by the same model. A
  self-check remains when Generate answered with the strongest model, the
  stronger ones are out until the end of the run, or `critique.start` names
  that model; own chains and `rank: any` keep their order.
- `gem install aireview` works without configuring models: when
  `AIREVIEW_DEFAULTS` is unset and neither `.aireview.yml`, the environment
  nor `--generate-model`/`--critique-model` names a model, the gem's own `config/defaults.yml` is loaded
  as the `bundled defaults` layer (the image defaults: the Gemini pool,
  timeouts, language). Setups with models of their own are unchanged.

## 2.2.1

- OpenAI reasoning models (`o1`, `o3`, `gpt-5`…) and search models
  (`gpt-4o-search-preview`…) get no temperature: RubyLLM 2 sends it as given
  (1.x replaced it with 1.0 or dropped it), and these models reject any
  other value with a bad request, which failed the run without trying a
  fallback model. The RubyLLM registry says which models take a
  temperature; a model it does not know is judged by its name, as 1.x did.
  `models check` is fixed the same way.

## 2.2.0

- Jev shadow mode (`llm.jev.shadow`, `LLM_JEV_SHADOW`, key `JEV_API_KEY`):
  after the LLM Critique the same candidates go to Jev (TypeSafe), a fast
  classifier, and its keep/reject/unverifiable decisions with the raw
  probabilities are logged next to the Critique verdicts. The report and the
  review key do not change; a Jev failure is a warning. The data is for
  choosing between an LLM and Jev as the critic later.
- Critique engine (`llm.critique.engine`, `LLM_CRITIQUE_ENGINE`,
  `--critique-engine`): `model` (the default, the LLM Critique as before) or
  `jev`. With `jev` Jev decides keep/reject without refining the wording;
  the candidates it cannot judge, and all of them when Jev fails, go to the
  LLM Critique with `llm.jev.fallback: model` (the default), or are
  rejected / fail the run with `fail`. Duplicates are dropped once over the
  merged verdicts. The report says how Jev took part. The Jev thresholds
  default to a provisional 0.5 until they are chosen from the shadow logs.
- The stages that need an LLM follow the engine: with Jev and
  `fallback: fail` the critique model, its key, its share of the context
  budget, the pool's critique policy and its `models check` probe are not
  required. `models check` probes Jev as well (counted only for the engine).
- The review key includes the Jev version, thresholds, fallback and
  question templates with `engine: jev`; with the default engine it does not
  change, except for runs with `--no-critique`: the unused critique policy
  of the pool (`critique.start`, `rank`, `allow_weaker`) no longer enters
  their key and is no longer validated, so such a review is redone once.
- `--dry-run` prints the Jev request for the stub candidate.
- The gem now packages `lib/**/*.yml` (the Jev questions).
- A pool of models from several providers: OpenAI, Anthropic and OpenRouter
  take their keys from `OPENAI_API_KEY(S)`, `ANTHROPIC_API_KEY(S)`,
  `OPENROUTER_API_KEY(S)`, and a string like `anthropic/claude-opus-4.5` in
  `LLM_MODELS` or a reserve names the provider (an OpenRouter model goes with
  the prefix: `openrouter/qwen/qwen3-coder`).
- `api_base` for a model of the pool, a stage and a reserve: several servers
  of your own in one pool. Such a model is named with its address, gets
  `LLM_API_KEY` or no auth — never a provider's key — and needs no key to
  start. Models without an address keep their names and review keys.

## 2.1.0

- An answer that is not valid JSON and that the provider cut off at the
  output limit (`max_tokens`) or blocked (`content_filter`) sends the stage
  to the next model without a repair request: the same model would cut the
  repair off too. The log names the reason. A valid answer is taken
  whatever the finish reason.
- Every LLM request logs the token counts the provider reported
  (`tokens: input=… output=… thinking=… cache_read=… cache_write=…`), one
  line per attempt; cache counts only when not zero. They are not summed:
  Gemini already counts thinking into output, and input leaves out cached
  tokens, so the prompt size is input + cache_read + cache_write.
- RubyLLM 2.0 (was 1.16). Output schemas are built with Schematist, which
  RubyLLM now ships instead of `ruby_llm-schema`; `json` goes back to 2.x,
  RubyLLM 2.0 requires `json < 3`.
- A structured answer is read as with RubyLLM 1.16: JSON that breaks the
  schema sends the stage to the next model at once, only a text that is not
  JSON gets a repair request.
- OpenAI stays on Chat Completions: RubyLLM 2.0 would switch it to the
  Responses API, which a compatible server behind `LLM_API_BASE` usually
  lacks.
- The critique schema goes to Chat Completions providers (Ollama,
  OpenRouter, OpenAI) with `strict: false`: its `refinement` is optional,
  and OpenAI strict mode rejects optional properties. Generate stays strict;
  Gemini gets no strict flag, as before.

## 2.0.2

- When the merge request changes while the review runs, the skip warning
  names the fields that changed (`sha`, `diff_refs`, `target_branch`,
  `title`, `description`) instead of printing only the new head.
- In `review_mode: once` the skip message names both the mode and whether
  the review is up to date (`the review is up to date`, `review inputs
  changed`, `review freshness is unknown`); a stale review gets a hint:
  retry the job in CI, `--force` outside of it.

## 2.0.0

Breaking: the review key of a shared pool includes the pool order and the
critique policy; a single chain without reserves gets three requests instead
of a seventeen-minute schedule; `LLM_PROVIDER` no longer re-targets models
that carry an explicit provider.

- Defaults shipped in the image: `config/defaults.yml` is a configuration
  layer between the built-in values and the project's `.aireview.yml`,
  enabled by `AIREVIEW_DEFAULTS` (set in the Dockerfile). A project needs no
  model names; `--dry-run` prints the layer every setting came from and
  warns when inherited reserves silently change provider.
- Shared model pool: `llm.models` (`LLM_MODELS`) in order of priority,
  `generate.start`, `critique.rank: not_below_generate|any` and
  `critique.allow_weaker`. Generate walks the pool round from its start;
  Critique takes the first live model not below the one that answered in
  Generate, never weaker unless allowed. A stage with a `model` of its own
  keeps an independent chain.
- Router: an overloaded model or a timeout gets one short retry, then a
  quarantine (`llm.overloaded_quarantine`, `LLM_OVERLOADED_QUARANTINE`,
  120 s) and the next model; the walk goes round the pool once every model
  has been tried, waiting for the nearest quarantine to end. Three requests
  per model per stage, counted across keys and including the JSON repair;
  the last model has no special schedule. A model the provider does not
  have (retired, a typo, not pulled into Ollama) is excluded for the run
  instead of failing it; a bare 404 stays fatal.
- An invalid result that the same model cannot repair excludes that model
  for the stage and restarts the stage on the next model with the original
  request; Critique keeps the candidates already obtained.
- `aireview models check`: two probe requests per model with the production
  schemas and validation, statuses `ok / missing / invalid / unverified /
  failed / skipped`, `--strict` turns a skipped (unreachable) Ollama into a
  failure. Meant for release pipelines and schedules.
- `templates/review.gitlab-ci.yml`: a job template projects include with
  `ref: stable`; every config variable is passed into the container by name.
- The log names the model that answered each stage and its place in the
  chain; the report notes a critique that ran on a weaker model.
- Fixed: with `json` 3.0 every provider answer failed to parse
  (`Faraday::ParsingError`, "wrong number of arguments") — `faraday` 2.14.4
  in the lockfile. The suite did not catch it because it stubs the network;
  `aireview models check` did.
- Internals: routing plans (`StageChains`, `ModelPool`) and the router's
  `ModelState` are objects, `ConfigLoader` owns loading and env parsing,
  `ResultParser` parses LLM results, `LlmClient` makes one request while
  the router retries. Specs run against the real RubyLLM classes.

## 0.3.0

- Fallback models per stage (`llm.<stage>.fallbacks`,
  `LLM_<STAGE>_FALLBACK_MODEL`) and fallback API keys (`GEMINI_API_KEYS`).
  An overloaded model or a timeout switches to the next model after one
  short retry; an exhausted daily quota switches to the next key without
  waiting; the last route keeps the full retry schedule.
- A time budget for the LLM part of the run (`llm.time_budget`,
  `LLM_TIME_BUDGET`, 30 minutes by default) bounds pauses and request
  timeouts; the built-in RubyLLM retries are disabled.
- The report names the fallback model a stage used; `--dry-run` prints the
  chains and the number of keys; `--no-fallbacks` disables the reserves.
- Candidates are checked against the diff shown to the model: a file outside
  the merge request drops the candidate, a line outside the shown hunks is
  reset, a quote not found in the diff is marked in the report and reported
  to Critique.
- Critique is skipped when Generate returns no candidates.
- Report limits are applied after selecting the findings to show, so a
  finding that is never shown no longer displaces a useful one.

## 0.2.1

- An overloaded LLM (503) gets a fifth attempt: the pauses are now about
  2, 5, 5 and 5 minutes. Rate limits and network errors keep their three
  retries.

## 0.2.0

- Context budget: `llm.max_prompt_chars` caps the request of each stage,
  `context.max_*_chars` cap the MR description, the Jira description and
  comments and the diff. The diff is cut by whole files and hunks, never in
  the middle of a hunk, and both stages share the same context.
- Truncation is marked in the prompt and reported in the review: the result
  line gets a `Partial review` suffix and a `Not reviewed` section lists the
  files and sections that were left out. `--dry-run` and `--verbose` show the
  sizes and the coverage.
- Renames, mode changes and empty new or deleted files are told apart from
  diffs GitLab did not return (too large, binary, empty without a reason); the
  latter are reported as not reviewed.
- Unparsable limits in the environment (`MAX_DIFF_CHARS=oops`) fail with a
  `ConfigError` instead of silently falling back to the defaults.
- A run fails with a clear error when not even one hunk fits next to the
  system prompt, or when the candidates push the Critique request over its
  limit.

## 0.1.1

- The prompts no longer ask the model to check whether dependency and image
  versions exist; candidates about nonexistent versions are rejected.
- An overloaded LLM (503) is retried up to three times with pauses of about
  2, 5 and 5 minutes instead of two retries of 1.5-2.5 minutes.

## 0.1.0

Initial release.

- Two-pass review of self-hosted GitLab merge requests: Generate finds
  candidate findings, Critique filters out the weak ones.
- Gemini and local Ollama providers via RubyLLM, with a separate provider,
  model and temperature per stage.
- Optional Jira issue context and per-project `review_instructions`.
- Path filtering and secret scrubbing before the diff reaches the LLM.
- A single updatable review note per merge request with `update` and `once`
  modes, Retry detection in GitLab CI and a staleness check before posting.
- `.aireview.yml` and `.env` discovery walking up from the working directory.
