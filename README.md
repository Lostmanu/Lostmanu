<h1 align="center">Hi, I'm Manuel</h1>

<p align="center">
  <b>Electronics and automation engineer · Spain</b><br>
  I measure AI evaluation suites against the papers they implement, and send the fixes.
</p>

---

I read evaluation code next to the benchmark it claims to implement. When a scorer, a sample id or a declared count doesn't match, I reproduce the gap with the real code, measure both directions (what it wrongly accepts and what it wrongly rejects) and open the fix upstream.

### Open-source fixes

Twenty-two merged across twelve organisations as of 15 December 2026.

| project | what was wrong | status |
|---|---|---|
| [inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2507) (UK AI Security Institute) | `worldsense` never evaluated a single `FALSE` or `IMPOSSIBLE` answer | **merged** |
| [inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2489) (UK AI Security Institute) | `apps` declared 5,000 samples and loaded 3,000 | **merged** |
| [inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2490) (UK AI Security Institute) | `bbh` declared 250 samples and loads 6,509 | **merged** |
| [gift-eval](https://github.com/SalesforceAIResearch/gift-eval/pull/216) (Salesforce AI Research) | two model-name mismatches hid iTransformer and split Zeus on the leaderboard | **merged** |
| [evalscope](https://github.com/modelscope/evalscope/pull/1773) (ModelScope) | BBH `dyck_languages` lost its brackets, so correct answers scored as wrong | **merged** |
| [kornia](https://github.com/kornia/kornia/pull/5098) (computer vision library) | a module-level cache kept tensors made under `inference_mode` or `torch.export`, which broke later normal calls | **merged** |
| [mteb](https://github.com/embeddings-benchmark/mteb/pull/5570) (Massive Text Embedding Benchmark) | `NeuCLIR2023Retrieval` ran on the 2022 queries and relevance judgements | **merged** |
| [physics-IQ](https://github.com/google-deepmind/physics-IQ-benchmark/pull/86) (Google DeepMind) | 40 test videos reuse their first recording, which was not documented; the PR adds a README note (see [#84](https://github.com/google-deepmind/physics-IQ-benchmark/issues/84)) | **merged** |
| [kumoss](https://github.com/InditexTech/kumoss/pull/319) (Inditex) | drift detection dropped Terraform replacements made with `create_before_destroy`, so a pending replacement could be reported as in sync | **merged** |
| [evalbench](https://github.com/GoogleCloudPlatform/evalbench/pull/677) (Google Cloud) | result columns with the same name were reduced to the last one, so `set_match` and `exact_match` gave 100 to a query that dropped one of them | **merged** |
| [cerbia](https://github.com/InditexTech/cerbia/pull/35) (Inditex) | a `SecretScanner` given `extra_patterns` appended them to the shared default list, so every default scanner in the process reported them too | **merged** |
| [karatetools-oss](https://github.com/InditexTech/karatetools-oss/pull/195) (Inditex) | configuration values containing `$` or `\` were changed or threw an exception | **merged** |
| [k8s-overcommit-operator](https://github.com/InditexTech/k8s-overcommit-operator/pull/117) (Inditex) | a change that only touched `tolerationSeconds` was treated as no change, so it never reached the managed Deployments | **merged** |
| [mseb](https://github.com/google-research/mseb/pull/594) (Google Research) | the Overall leaderboard average counted the inactive Segmentation task as 0, which cut every average to 6/7 of the mean over the active tasks | **merged** |
| [mcp-server-simulator-ios-idb](https://github.com/InditexTech/mcp-server-simulator-ios-idb/pull/90) (Inditex) | `install app` returned a made-up bundle ID built from the file name instead of the one idb reports | **merged** |
| [evalbench](https://github.com/GoogleCloudPlatform/evalbench/pull/711) (Google Cloud) | two records shared one line in the `bat-interact` example dataset, so the loader failed and the dataset could not be loaded | **merged** |
| [physics-IQ](https://github.com/google-deepmind/physics-IQ-benchmark/pull/97) (Google DeepMind) | the README example imported the templater module under a different name from the one the script uses, so a new templater was not found, and three folder names did not match the datasets | **merged** |
| [gh-sherpa](https://github.com/InditexTech/gh-sherpa/pull/206) (Inditex) | cropping a branch name to `max_length` could cut into the issue id, so `GH-1234` became `GH-123` and pointed to another issue; it now warns, and a new `keep_issue_id` option keeps the id whole | **merged** |
| [docker-agent](https://github.com/docker/docker-agent/pull/5038) (Docker) | `git_log` returned `No commits found.` when `path` was a directory, even when commits touched files below it | **merged** |
| [adk-python](https://github.com/google/adk-python/pull/7715) (Google) | `final_response_match_v2` dropped judge verdicts that were not lowercase, such as `Invalid`, so a response that most judge samples called invalid could pass | **incorporated into main** as [f9c5331](https://github.com/google/adk-python/commit/f9c5331fbc5bfb86cdbdfa2ed4f88ba62e1c49f8) |
| [PyRIT](https://github.com/microsoft/PyRIT/pull/4715) (Microsoft) | when the target answered with a JSON string instead of a list, `VariationConverter` returned its first character instead of raising `InvalidJsonException` | **merged** |
| [karatetools-oss](https://github.com/InditexTech/karatetools-oss/pull/272) (Inditex) | the OpenAPI generator stopped with `Duplicate key` when an operation had more than one tag | **merged** |
| [codex-security](https://github.com/openai/codex-security/pull/2855) (OpenAI) | the Markdown exploitability report did not escape `_` in report text, so GitHub showed `__proto__` as a bold `proto` | **merged** |
| [inspect_evals](https://github.com/UKGovernmentBEIS/inspect_evals/pull/2491) (UK AI Security Institute) | `bbh` scored answers by suffix match | open |
| [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness/pull/4215) (EleutherAI) | BBH few-shot answers of `(Q)` could never score | open |
| [AIOpsLab](https://github.com/microsoft/AIOpsLab/pull/203) (Microsoft) | keyword `submit()` calls were graded as an empty answer | open |
| [RULER](https://github.com/NVIDIA/RULER/pull/114) (NVIDIA) | five effective-length entries in the README results table did not follow the table's own threshold rule | open |
| [evalbench](https://github.com/GoogleCloudPlatform/evalbench/pull/738) (Google Cloud) | a colon inside a string literal was read as a bind parameter, so a query with `LIKE '_:%:__.___'` failed before it reached the database and scored 0 | open |
| [huggingface.js](https://github.com/huggingface/huggingface.js/pull/2941) (Hugging Face) | in `@huggingface/jinja`, a `for` loop that unpacks tuples, such as `{% for a, b in [(1, 2), (3, 4)] %}`, threw `Cannot unpack non-iterable type: TupleValue` | open |
| [stickler](https://github.com/awslabs/stickler/pull/726) (AWS Labs) | `NumericComparator` dropped the `E` of scientific notation, so `"1.5E+3"` read as 1.53 and `"5.0E-7"` as no number | open |

> "Minimal, root-cause fix with well-scoped tests." (evalscope maintainer, reviewing [#1773](https://github.com/modelscope/evalscope/pull/1773))

### Selected work

- **[Ninety-Three Wrong Claims](https://github.com/Lostmanu/ninety-three-wrong-claims)**: a research programme on crypto perpetual-futures microstructure that found no edge, published with the register of the 93 claims it got wrong and who or what caught each one.
- **[quant-system](https://github.com/Lostmanu/quant-system)**: the laboratory behind it, with 476 tests and a mutation harness that proves each guard actually fails when it should.
- **[ifs-aifs-siar](https://github.com/Lostmanu/ifs-aifs-siar)**: ECMWF IFS and AIFS solar radiation forecasts against 34 SiAR ground stations in Spain.

### How I work

I preregister what counts as success before the data exists, and I build controls that have to prove they bite. I also keep a public record of every claim of mine that turned out to be false.

---

<h3 align="center">Languages</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge" alt="MATLAB">
  <img src="https://img.shields.io/badge/Simulink-E16737?style=for-the-badge" alt="Simulink">
  <img src="https://img.shields.io/badge/PLC-IEC%2061131--3%20Structured%20Text-2E7D32?style=for-the-badge" alt="PLC (IEC 61131-3 Structured Text)">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
</p>

<h3 align="center">Tools</h3>

<p align="center">
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">
</p>

---

<h3 align="center">Get in touch</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/manuel-beardo-campo-804a9b201/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc%2BPHBhdGggZmlsbD0nd2hpdGUnIGQ9J00yMC40NSAyMC40NWgtMy41NnYtNS41N2MwLTEuMzMtLjAyLTMuMDQtMS44NS0zLjA0LTEuODUgMC0yLjE0IDEuNDUtMi4xNCAyLjk0djUuNjdIOS4zNVY5aDMuNDF2MS41NmguMDVjLjQ4LS45IDEuNjQtMS44NSAzLjM3LTEuODUgMy42IDAgNC4yNyAyLjM3IDQuMjcgNS40NnY2LjI4ek01LjM0IDcuNDNhMi4wNiAyLjA2IDAgMSAxIDAtNC4xMyAyLjA2IDIuMDYgMCAwIDEgMCA0LjEzek03LjEyIDIwLjQ1SDMuNTZWOWgzLjU2djExLjQ1ek0yMi4yMiAwSDEuNzdDLjc5IDAgMCAuNzcgMCAxLjczdjIwLjU0QzAgMjMuMjMuNzkgMjQgMS43NyAyNGgyMC40NWMuOTggMCAxLjc4LS43NyAxLjc4LTEuNzNWMS43M0MyNCAuNzcgMjMuMiAwIDIyLjIyIDB6Jy8%2BPC9zdmc%2B" alt="LinkedIn">
  </a>
  <a href="mailto:manuel.beardo115@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>
</p>
