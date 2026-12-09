# Does the headline hold?

**Using Claude to audit who a bacterial vaginosis trial actually studied.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sckadoodle/bv-trial-audit/blob/main/bv_trial_audit.ipynb)

A clinical trial's abstract tells you whether the intervention worked. It rarely tells you **for
whom** it worked, or how much of the enrolled population the headline number really covers.

That gap matters in bacterial vaginosis. BV prevalence and vaginal community state types differ
sharply across populations, so a live biotherapeutic that establishes well in one group may not in
another. Trials do report this, usually a few layers down: a demographic table, a subgroup analysis,
a dropout count, a line in the discussion.

This notebook reads the open-access full text of six BV probiotic and live-biotherapeutic trials and
asks Claude to extract, for each one:

- the headline claim, in the paper's own words
- who was enrolled, and who completed
- how outcomes varied across subgroups, where reported
- whether the paper's own conclusion is scoped to the population it studied

It then prints a side-by-side table and flags the trials whose conclusions reach further than their
reported evidence.

Every paper is audited three times, and the notebook reports what the runs agreed on.

## Running it

1. Click the Colab badge above.
2. Add an [Anthropic API key](https://console.anthropic.com) as a Colab secret named
   `ANTHROPIC_API_KEY` (key icon in the left sidebar, notebook access on).
3. Run all cells. A full run is three calls per paper and still costs well under a dollar; set
   `N_RUNS = 1` for a third of the cost and none of the stability information.

Nothing else is needed. Full texts are fetched at runtime from the
[PubMed Central Open Access subset](https://www.ncbi.nlm.nih.gov/pmc/tools/openftlist/); no login,
nothing paywalled, nothing redistributed here.

To audit a different set of papers, swap the PMC IDs in the `TRIALS` list.

## Design notes

Three choices in the prompt do most of the work:

- **Quotes, not summaries.** Every extracted field carries the sentence it came from, so a claim can
  be checked against the paper in seconds.
- **"Not reported" is not "no difference."** These get conflated constantly and mean opposite
  things: one is a gap in the evidence, the other is evidence.
- **Scope, not quality.** Whether a conclusion is bounded by the population studied is answerable
  from the text. Whether the trial was well designed is not, and is left to the reader.
- **Nothing is dropped.** A paper PMC cannot serve stays in the table marked *not assessed*, with the
  reason attached, rather than disappearing from the output. `MANUAL_TEXT` takes pasted full text for
  any paper reachable another way. A study that silently vanishes from an audit is the failure the
  audit is supposed to catch.
- **Verdicts carry their own stability.** Each paper is audited three times and the table reports the
  answer most runs gave, with the agreement shown per field. This exists because running an earlier
  version twice changed two of the six `conclusion_scoped` verdicts. A quoted sentence can be checked
  against the paper by anyone; a verdict cannot, so a verdict reported without its variance is worse
  than a quote. Only the numeric and categorical fields are compared — the quoted fields differ in
  wording between runs without differing in substance, and scoring those as exact strings would
  report instability that is not there.

## What this is not

A reading aid, not an adjudicator. Claude is good at pulling structured facts out of long papers at
speed; it is not good at deciding whether a trial is sound. The last section of the notebook records,
by hand, where the extraction held up and where it needed correcting. That section is the point of
the exercise as much as the table is.

Not medical advice.

## License

Code: MIT (see `LICENSE`). The papers themselves remain under their own licenses and are not
redistributed here.

---

Built by [Samantha Kalla](https://www.linkedin.com/in/samantha-kalla-360316149/).
