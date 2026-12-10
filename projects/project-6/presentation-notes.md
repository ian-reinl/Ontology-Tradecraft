# Project 6: Running Notes for the Presentation

A running log of what we built, why, and what we learned. It's written so Claude
can rebuild the story when we make the presentation and video. More is better
here; we'll filter it down later.

**How to use this file:** add to it at the end of every work session. Record
decisions together with their reasons, keep the exact numbers, and note anything
that went wrong and how we fixed it. Those make the best slides.

---

## 0. The assignment, and how these notes map to it

**Course:** Ontology Tradecraft, Week 6 final project.
**Option chosen:** **Option 2, Ontology Mapping Pipeline.** Build a pipeline
that uses LLMs to generate, evaluate and validate ontology mappings.
**Our version:** map **FIBO's People ontology** (FND/AgentsAndPeople/People)
onto **CCO**, the Common Core Ontologies, which already include **BFO**, the
Basic Formal Ontology.

The presentation must include (from the project README):

| Required part | Where the material is in these notes |
|---|---|
| Option selected and how you understood the task | §1, §2 |
| System architecture: inputs and expected outputs | §3 |
| Demonstration of the semantic pipeline | §4 (step by step), §8 (demo ideas) |
| Verifying correctness: reasoners, SHACL, SPARQL QC, CI | §4 Steps 3, 7, 8; §6 |
| Display and description of deliverables | §3 outputs table, §4 |

Option 2's list of what the LLM should contribute, and where we do each one:

| LLM contribution (README) | Where in our pipeline |
|---|---|
| Rewriting labels and definitions to aid matching | **Step 3**: Aristotelian rewrites of all 53 People definitions |
| Generating candidate mapping axioms | **Step 3** (new FIBO axioms) and **Step 6** (bridge axioms) |
| Producing mapping explanations or rationales | **Step 6**: Claude explains each match decision |
| Scoring mapping plausibility | **Steps 5–6**: similarity scores, then Claude's four-way verdict |
| Suggesting SHACL or SPARQL QC constraints | **Step 8**: Claude suggests QC queries and SHACL shapes |

---

## 1. The big idea, in one paragraph

FIBO (the Financial Industry Business Ontology) and CCO describe some of the
same things (people, names, birth certificates, addresses, citizenship) in
different ways. A mapping says "this FIBO term means the same as, or is narrower
than, that CCO term." Doing this by hand is slow, and plain string matching
misses a lot. Our pipeline:
1. pulls out every term,
2. has Claude rewrite FIBO's definitions into a strict "An A is a B that C" form
   and turn them into logic,
3. finds candidate matches by comparing the *shape* of each term's logic and the
   *text* of its labels and definitions,
4. has Claude judge each candidate,
5. checks the whole result with a reasoner, SPARQL QC, SHACL and CI.

---

## 2. How I understood the task: key design decisions, with reasons

These are the "why" moments. Each one is a candidate slide or talking point.

1. **FIBO People as the source ontology.** It's a small, real-world module with
   53 terms of its own (31 classes, 10 object properties, 12 datatype
   properties) that overlaps CCO's agent and information-entity modules.

2. **Enrich FIBO only; never change CCO.**
   - I see CCO as the reference ontology, and I'm biased toward leaving it as
     its authors wrote it.
   - Step 3 adds axioms only to FIBO, in a separate file.
   - We checked the alternative. CCO is also lightly axiomatized: only 140 of
     1,422 classes (10%) have rules. By module: Agent 35%, Information Entity
     23%, Time 48%, Quality 0%, Artifact 3%. The modules People maps into have
     the most rules, so matching on that side will lean on labels and
     definitions (Step 5).
   - Decision: **keep FIBO-only enrichment.**

3. **Two bridge files, not one.** I wanted it to be possible to map CCO terms
   onto FIBO terms too, without editing CCO. So Step 6 sorts each bridge axiom
   into one of two files:
   - `bridge-fibo-to-cco.ttl`: FIBO term ⊑ CCO term ("FIBO is narrower"). This
     leaves CCO's meaning alone.
   - `bridge-cco-to-fibo.ttl`: CCO term ⊑ FIBO term, plus every equivalence.
     These *add* FIBO meaning to CCO.
   - Rule: if an axiom adds anything to what a CCO term means, it goes in the
     second file.
   - Why it matters: Step 7 runs the reasoner twice (first file only, then
     both). If something breaks only in run 2, the cause is in the CCO-to-FIBO
     file. The two files can also be merged later with `robot merge`.

4. **Claude gives one of four verdicts per candidate pair:** *FIBO narrower*,
   *CCO narrower*, *equivalent*, *no match*.

5. **Fresh, simple scripts instead of reusing old project code.** I chose to
   write new scripts for Steps 2 and 3 rather than adapt Project 3 or Project 5
   code, so every line is something I understand and can explain.

6. **Claude works with labels, not IDs.** An earlier Step 3 design had Claude
   use a special vocabulary of short IDs (CURIEs). I rejected it as "overly
   complicated." Instead, Claude does what I would do by hand: read the
   extracted CSV, look at parents and definitions, write Aristotelian
   definitions, and turn them into axioms using the same human-readable labels
   I see. The script converts labels back to IRIs.
   - It's safe because the merged FIBO file has 631 labels and none is shared
     by two terms, so each label maps to exactly one IRI.

7. **subClassOf only, not equivalentClass, for Step 3 axioms.** It's safer: we
   claim "every A has this," not "anything with this is an A."

8. **Axioms for classes only.** All 53 terms get a new definition, because
   Step 5 compares definitions, but only the 31 classes get axioms.

9. **The pipeline runs end to end with no human checkpoint.** I wanted it to run
   without me touching it. My review happens afterwards (Step 9), using the
   logged CSVs.

10. **No extra named parents in Step 3** (decided 2026-12-10). I asked whether
    Claude should also add plain `A subClassOf B` links. We checked:
    - Step 4's fingerprint script (`compare_structures.py`) ignores named
      parents. It only counts restrictions.
    - Steps 5 and 6 already see the genus in the rewritten definition text.
    - So extra parents wouldn't help *find* matches. They would only add
      inference paths in Step 7, at the risk of putting a term in the wrong
      part of the tree.
    - Decision: skip for now; add by hand later if review shows a need.

11. **Rigor plus CI (continuous integration).** I added a Step 8 so the project
    covers the README's "verifying correctness" requirement:
    - SPARQL QC queries and SHACL shapes suggested by Claude, then reviewed by me.
    - A GitHub Actions workflow that re-runs the pipeline.
    - The answer cache (§4 Step 3) means CI can re-run without calling the API.

---

## 3. System architecture: inputs, processing, outputs

```
FIBO release (master_2026Q3) ──robot merge──► fibo-people-merged.ttl ─┐
CCO 2024-11-06 (includes BFO) ───────────────► cco_merged.ttl ────────┤
                                                                       ▼
                     Step 2  extract_terms.py (rdflib + SPARQL)
                       ├─► fibo_people_terms.csv   (53 terms)
                       └─► cco_bfo_terms.csv       (1,699 terms)
                                                                       ▼
                     Step 3  step3_axioms.py (Claude Opus 5.5)
                       ├─► step3_definitions.csv   (Aristotelian rewrites)
                       ├─► step3_axioms.csv        (every proposal + status)
                       └─► fibo-people-step3.ttl   (new FIBO axioms only)
                                                                       ▼
                     Step 4  compare_structures.py   → shape-match candidates
                     Step 5  label/definition similarity → text-match candidates
                     Step 6  Claude judges each pair  → bridge-fibo-to-cco.ttl
                                                        bridge-cco-to-fibo.ttl
                     Step 7  HermiT/ELK, two runs     → consistency report
                     Step 8  SPARQL QC + SHACL + GitHub Actions CI
                     Step 9  my review;  Step 10 write-up + presentation
```

**Inputs**
- FIBO `master_2026Q3`, downloaded whole from GitHub. The source file is
  `FND/AgentsAndPeople/People.rdf`.
- CCO merged file, release 2024-11-06, which already contains BFO.
- `bfo-core.ttl`, for reference only.

**Outputs so far** (paths relative to `projects/project-6/`)

| File | What it is |
|---|---|
| `src/ontologies/fibo/fibo-people-merged.ttl` | People plus all its imports in one file, 717 KB, no live imports |
| `src/ontologies/cco/cco_merged.ttl`, `src/ontologies/bfo/bfo-core.ttl` | The reference side |
| `src/extract_terms.py` | Step 2 script |
| `src/data/fibo_people_terms.csv`, `src/data/cco_bfo_terms.csv` | Step 2 tables |
| `src/step3_axioms.py` | Step 3 script |
| `src/data/step3_definitions.csv`, `src/data/step3_axioms.csv` | Step 3 logs |
| `src/axioms/fibo-people-step3.ttl` | New FIBO axioms (separate file; originals never edited) |
| `src/cache/step3_answers.json` | Saved Claude answers, for reproducible re-runs |
| `requirements.txt` | rdflib 7.6.0, anthropic 2.3.0, python-dotenv 1.2.4 |

**Tools:** ROBOT (merge, reason), Protégé (inspection), Python with rdflib +
SPARQL, pandas, pyshacl, the Anthropic Python SDK (Claude Opus 5.5), HermiT,
and GitHub Actions (planned).

---

## 4. The pipeline, step by step: what we did, what happened, numbers

### Step 1: Gather the files (done; commit fd689d3)
- **First attempt:** a `fetch_fibo.py` script. I found it a weird way to do it
  and switched to downloading the whole FIBO release from GitHub and merging
  with ROBOT. The script was later deleted.
- **Problem 1: Protégé loaded the wrong version of FIBO's imports.** Protégé
  only reads a catalog file in the folder of the file you open. FIBO's catalog
  sits at the root of the release, so Protégé fetched imports from the web
  (`master/latest`) instead of the local release.
  - **Fix:** merge with ROBOT using `--catalog` pointing at FIBO's root
    `catalog-v001.xml`.
  - Lesson: always merge FIBO with ROBOT; don't trust Protégé's import
    resolution for it.
- **Problem 2: one import was offline.** `https://www.omg.org/spec/Commons/RegulatoryAgencies/`
  returned HTTP 522, a server error.
  - **Fix:** I added a local copy and a catalog line that redirects that IRI to
    `./omg/Commons/RegulatoryAgencies.rdf`.
- **Problem 3: a ROBOT option mislabeled terms.** `--annotate-defined-by`
  stamped 547 imported terms as "defined by" the wrong ontology.
  - **Fix:** re-merged without it.
- The merge command:
  `robot merge --catalog <FIBO root>/catalog-v001.xml --input <FIBO root>/FND/AgentsAndPeople/People.rdf --output src/ontologies/fibo/fibo-people-merged.ttl`
- Result: 717 KB, no imports left, nothing from `master/latest`.
- I noticed individuals like "Day" and "Department" in the merge. Those come
  from FIBO's own imported modules, not from a mistake on our side.
- **CCO + BFO:** I wondered about merging BFO into CCO myself. We found
  `cco_merged.ttl` already includes BFO (an earlier claim that BFO labels were
  missing was wrong). A test merge only added duplicate definitions, so it was
  deleted and we use `cco_merged.ttl` as is.

### Step 2: Pull out the important parts (done; commit 24a480c)
- **Script:** `src/extract_terms.py`, which uses rdflib + SPARQL. I chose to
  write it fresh instead of reusing Project 3 code. ROBOT's export was rejected
  because it left the unlabeled `xsd:string` blank.
- **SPARQL queries** (I studied each one; see §5):
  - `Q_TERMS`: every named class and property, with its kind.
  - `Q_TEXT`: labels, definitions, synonyms and notes. FIBO and CCO use
    different annotation properties for the same idea, so several map to one
    column.
  - `Q_LINKS`: parents, equivalents, disjoints, domain, range and inverse. It
    reads symmetric links in both directions and expands CCO's "all disjoint"
    groups.
  - `Q_RESTRICTIONS`: one-level rules such as "has gender exactly 1 string."
  - `Q_CHARACTERISTICS`: functional, transitive and so on.
  - `Q_MODULE`: CCO's "curated in ontology" annotation.
- **CSV columns:** iri, kind, label, definition, synonyms, notes, module,
  parents, restrictions, equivalent, disjoint, domain, range, inverse,
  characteristics, chain. Lists inside a cell are joined with " | ".
- **Results:**
  - `fibo_people_terms.csv`: **53 terms** (31 classes, 10 object properties,
    12 datatype properties).
  - `cco_bfo_terms.csv`: **1,699 terms**. It has 98 `[complex: see ontology]`
    markers (nested rules too deep for one cell) and 86 terms without a
    definition, 85 of them kinship properties.
- **What the data showed about FIBO People's rules:**
  - 43 restrictions in all: **21 "exactly 1", 12 "min 0", 10 "some".**
  - Only **8 of 31 classes** have some/only/value rules.
  - **`person` has none at all.**
  - "min 0" rules say nothing logically ("has zero or more"), so a reasoner
    can't catch mistakes involving them.
  - Step 4 drops cardinality rules, which would leave most People classes with
    no logical fingerprint. **That is the motivation for Step 3.**
- Known small flaw: `load_labels` doesn't prefer en-US labels over en-GB.

### Step 3: Turn definitions into logic (in progress, 2026-12-10)
- **Goal:** do what I'd do by hand with the Step 2 data. For each term:
  1. Pick the genus (B) from its FIBO parents.
  2. Rewrite the definition as an **Aristotelian definition**, "An A is a B
     that C." B is the genus (the kind of thing); C is the **differentia** (what
     sets A apart from other Bs).
  3. Turn the definition into OWL axioms in a separate file.
- **Script:** `src/step3_axioms.py`, one command, no human checkpoint. Its
  blocks:
  1. **Settings**: paths, model, prices, 4 parallel calls.
  2. **Answer form**: pydantic classes. `Answer` = parent, definition, axioms.
     `Axiom` = property, keyword (some | only), filler. **Structured output**
     forces Claude to answer in exactly this shape.
  3. **Instructions**: the task in plain English plus the *whole* People CSV
     (labels, no IRIs), the same in every call. Rules in the prompt:
     - Keep FIBO's meaning.
     - State only what is true of every member; zero axioms is fine.
     - Use only labels that appear in the data.
     - Datatype properties take datatypes; object properties take classes.
     - Respect domain and range.
     - Don't repeat rules the term or its genus already has.
     - "min 0" can become "some" if the definition says every member has it.
     - At most 3 axioms per term.
  4. **Calling Claude with an answer cache**:
     - Opus 5.5 at effort "high".
     - Prompt caching on the system prompt (about 5,200 tokens), so the CSV is
       paid at full price roughly once.
     - Server-side fallback in case a safety filter declines.
     - Each answer is saved under a sha256 fingerprint of the exact question.
       Re-runs are free and identical, and CI can re-run without an API key.
  5. **Labels → IRIs**: lookup tables from the merged FIBO file (326 property
     labels, 318 class/datatype labels). Each proposed axiom gets a status:
     - **added**
     - **label not found** (skipped; the script doesn't guess)
     - **wrong filler type** (for example, a datatype property paired with a class)
     - **already in FIBO**: the same rule exists, *or* FIBO's "exactly n" /
       "min n" with n ≥ 1 already implies the "some"
  6. **Outputs**:
     - two CSVs;
     - a `.ttl` file with only the added axioms, each written as
       `Class subClassOf [ onProperty p ; someValuesFrom f ]`;
     - stable blank-node names, so re-runs are byte-identical.
  7. **Main**: asks only about uncached terms, checks that each chosen parent
     really is a listed parent, writes the files, and prints the summary and cost.
- **Setup:** installed anthropic 2.3.0 and python-dotenv 1.2.4 into `.venv`
  (pinned to the versions that worked in Project 5). Added `requirements.txt`.
- **Offline test before any API call** (no cost):
  - adult + "has age of majority some age of majority" → added
  - has gender + country → wrong filler type
  - a made-up property → label not found
  - birth certificate + "is identified by some birth certificate identifier" →
    already in FIBO, because FIBO says "exactly 1"
- **Problem: 401 "invalid x-api-key".** The old Project 5 key in `.env` was no
  longer valid. The script read it correctly (106 chars, `sk-ant-` prefix), so
  the key itself was dead. I made a new key and put it in the repo-root `.env`,
  which is hidden from git by `.git/info/exclude`.
- **`--limit 3` test run:** 3 calls, **$0.11**, all 3 parents valid.

  | term | genus | new definition | axioms |
  |---|---|---|---|
  | adult | person | "An adult is a person who has attained the age of majority as defined in some jurisdiction." | **has age of majority some age of majority** (added). FIBO only had "min 0". |
  | age of majority | legal age | "An age of majority is a legal age at which someone acquires the rights and responsibilities of an adult in the jurisdiction concerned." | none |
  | birth certificate | certificate (over *identity document*) | "A birth certificate is a certificate that is either an original document certifying the circumstances of a person's birth or a certified copy or representation of the ensuing registration of that birth." | none |

  - **Talking point:** adult shows the whole point of Step 3. "min 0" became
    "some," so adult now has a real logical fingerprint. OWL still can't say
    "has *reached* that age"; that stays in the text definition.
  - FIBO's definitions are already genus-differentia-ish ("person who..."), so
    many rewrites mostly add the "An A is a B that C" framing.
  - I agreed with "certificate" as the genus for birth certificate.
- **Full run (53 terms, 2026-12-10):**
  - 50 new calls (3 came from the cache), **$0.33**. Tokens: 301,484 cache
    reads, 26,216 cache writes, 5,910 input, 5,812 output. Prompt caching did
    its job: most of the CSV was read from the cache at about 5% of the normal
    price.
  - **53 definitions, 53/53 parents valid** (each genus is one of the term's
    FIBO parents).
  - **Only 5 axioms proposed, and all 5 added:**

    | class | new axiom | note |
    |---|---|---|
    | adult | has age of majority **some** age of majority | replaces FIBO's empty "min 0" |
    | legal working age person | has minimum legal working age **some** legal working age | replaces "min 0" |
    | national identification number scheme | defines **some** national identification number | |
    | passport number identification scheme | defines **some** passport number | |
    | person name | is name of **some** person | |

  - **`person` still has no axioms.** Claude was very cautious: 26 of 31
    classes got none. That follows the prompt ("if in doubt, leave it out";
    "only labels from the data"). It's a finding worth discussing: a cautious
    LLM is trustworthy but adds few fingerprints.
  - Interesting genus picks:
    - passport number → *national identification number*
    - identity document → *legal document*
    - person → *party* ("an individual human being with consciousness of self")
  - **Weak spot: property definitions read awkwardly.** The template "An A is a
    B that C" with property labels gives sentences like "A has family name is a
    has person name that...". A few skip the "A". This could hurt Step 5
    definition similarity; consider a property-specific template ("*has X*
    relates a person to...").
  - **Cache re-run:** 0 API calls, $0.00, and all three output files
    byte-identical (checked with md5). Reproducibility confirmed.
- **Prompt revision v2 (2026-12-10)**, made because v1 was too cautious and its
  property definitions were awkward. Two changes to the instructions:
  1. **Property template:** "'<term>' is a '<genus>' relation that links
     <subject> to <object> <differentia>." Class template unchanged.
  2. **Push for more axioms where justified:** "Aim to capture the differentia
     and what is essential in logic." Look at properties whose domain is the
     term or its parents, and propose "some" when the link is true of every
     member. Still: leave out claims true only of some members, or only when a
     record happens to be complete.
  - v1 outputs are kept in the session scratchpad (`step3-v1/`) for a
    before/after comparison.
- **v2 full run:** 53 calls (the prompt changed, so every cache fingerprint
  changed), **$0.40**. 53/53 parents valid. **8 axioms, all added** (v1 had 5):

  | class | axiom | new in v2? |
  |---|---|---|
  | adult | has age of majority some age of majority | |
  | legal working age person | has minimum legal working age some legal working age | |
  | legal working age person | has age some age | yes |
  | minor | has age some age | yes (minor had no rules at all before) |
  | national identification number scheme | defines some national identification number | |
  | passport number | identifies some passport | yes |
  | passport number identification scheme | defines some passport number | |
  | person name | is name of some person | |

  - **Property definitions now read well.** Before (v1): "A has family name is
    a has person name that indicates...". After (v2): "'has family name' is a
    'has person name' relation that links a person to the name they share in
    common with the other members of their family, as distinguished from their
    given name." **Good before/after slide.**
  - **Why `person` still gets no Step 3 axiom, and why that's correct.**
    FIBO already gives person 8 rules:
    - "exactly 1": has date of birth, has place of birth, has gender
    - "min 0": has citizenship, has date of death, has residence, has age,
      has name

    Claude didn't repeat the "exactly 1" rules, which is what the prompt asked.
    **This makes the Step 4 decision important.** If Step 4 *drops* "exactly"
    rules, person loses all three and ends up with no fingerprint. If Step 4
    *converts* "exactly 1" → "some", person keeps "has date of birth some date
    of birth", "has place of birth some place of birth" and "has gender some
    xsd:string". (Correction to an earlier claim: person has no
    *some/only/value* rules, but it does have cardinality rules.)

### Steps 4–10: still to do
- **Step 4:** remove cardinality rules (or convert "exactly 1" → "some" instead
  of dropping them; to decide), then run `compare_structures.py` on both sides.
  - Known bugs in that script, to fix only after asking me: it skips `onDataRange`
    restrictions (such as `has gender`), and `normalize_families` adds 1 instead
    of the count.
  - Fact checked 2026-12-10: the script ignores named parents and only
    fingerprints restrictions.
- **Step 5:** label and definition similarity. Lowercase labels first. Uses the
  Step 3 rewrites.
- **Step 6:** Claude's four-way verdicts → two bridge files.
- **Step 7:** reasoner, two runs.
- **Step 8:** SPARQL QC + SHACL + GitHub Actions.
- **Step 9:** my review.
- **Step 10:** write-up and presentation.

---

## 5. Things I learned (good for the "how I understood it" part)

### SPARQL lessons (5 lessons, done on the Step 2 queries)
- `VALUES` makes a small inline table. We used it to map many annotation
  properties to one CSV column.
- `UNION` gives "this pattern OR that pattern." We used it to read symmetric
  links backwards.
- Property paths such as `rdf:rest*/rdf:first` walk an RDF list (for example,
  members of an `AllDisjointClasses` group).
- `FILTER isIRI(?x)` drops blank nodes (unnamed nodes such as restrictions).
- `OPTIONAL` and `COALESCE` handle missing values.
- Restrictions on datatypes use `owl:onDataRange`, not `owl:onClass`. Missing it
  hides rules such as `has gender`.
- Practice answers I wrote:
  - an "N rows" reasoning question about one class with two values → 2 rows;
  - a case-sensitivity trap ("Person" vs "person") → 0 rows;
  - an AllDisjoint group of 4 → 12 rows, and why the `FILTER (?term != ?value)`
    is needed;
  - what changes if you remove the `onDataRange` branch;
  - how to add `skos:example` as a new column.
- Mistakes I made and learned from: a missing `FILTER` keyword or closing `}`,
  repeating the subject after `;`, filtering the wrong variable, selecting
  unbound variables, label joins silently dropping rows, mixing up IRIs and
  labels.

### Ontology concepts that came up
- **Aristotelian definition:** genus + differentia.
- **"min 0" is logically empty**, and FIBO uses it a lot.
- **"exactly 1" implies "some"** (at least one), which is why the script treats
  "some" as a duplicate when FIBO already says "exactly 1".
- **subClassOf vs equivalentClass:** a necessary condition vs necessary and
  sufficient.
- **Datatype vs object properties:** different kinds of filler.
- **Named-class parents vs restriction "parents":** fingerprints only see
  restrictions.
- **Catalog files** and why Protégé and ROBOT resolve imports differently.
- **Unsatisfiable class:** a class that can't have any members; the reasoner
  flags it.

### LLM engineering concepts that came up
- **Structured output** (a fixed answer form) vs free text.
- **Prompt caching:** pay once for the big shared part of the prompt.
- **An answer cache keyed by a fingerprint of the question:** reproducible and
  free to re-run, and it lets CI work without API calls.
- **Effort level** on Opus 5.5, used instead of a temperature setting.
- **Server-side fallback** for refusals.
- **Keeping the API key out of code and git:** `.env` + `python-dotenv` + git
  exclude.

---

## 6. Verification plan and results (fill in as we go)

| Check | When | Result |
|---|---|---|
| Step 3 offline test of the label lookup | 2026-12-10 | all 4 statuses behaved correctly |
| Step 3 `--limit 3` | 2026-12-10 | 3 calls, $0.11, 3/3 parents valid, 1 axiom added |
| Step 3 full run | 2026-12-10 | 50 calls, $0.33, 53/53 parents valid, 5 axioms added, 0 rejected |
| Step 3 cache re-run (0 calls, identical files) | 2026-12-10 | 0 calls, $0.00, md5 identical for all 3 files |
| Step 3 v2 prompt, full run | 2026-12-10 | 53 calls, $0.40, 53/53 parents valid, 8 axioms added, 0 rejected |
| HermiT early check: merged FIBO + Step 3 v2 axioms | 2026-12-10 | **Pass**: consistent, 0 unsatisfiable classes (ROBOT exit 0, about 3 s) |
| HermiT **negative control**: plus a planted bad axiom "minor disjointWith person" | 2026-12-10 | **Caught**: 2 unsatisfiable classes, `minor` and `emancipated minor` (inherited via subClassOf). Shows the check isn't vacuous. |
| Step 7 reasoner, two runs | later | |
| Step 8 SPARQL QC, SHACL, CI | later | |

---

## 7. Cost log

| Run | Calls | Cost |
|---|---|---|
| Step 3 `--limit 3` | 3 | $0.11 |
| Step 3 full run | 50 | $0.33 |
| Step 3 cache re-run | 0 | $0.00 |
| Step 3 v2 prompt, full run | 53 | $0.40 |
| **Total so far** | 106 | **$0.84** |

---

## 8. Ideas for the presentation and demo

- **Opening hook:** "FIBO People's `person` class has zero logical rules. How
  do you match something with no fingerprint?"
- **Before/after slide:** adult's FIBO rule "has age of majority **min 0**"
  (says nothing) → Step 3 "has age of majority **some** age of majority" (says
  something).
- **Architecture diagram:** §3.
- **Live demo idea:** run `step3_axioms.py` twice.
  - The second run makes 0 API calls thanks to the cache. This shows
    reproducibility.
  - Then open `step3_axioms.csv` and show the statuses (added / label not
    found / wrong filler type / already in FIBO). This shows the
    LLM-plus-symbolic guardrails.
- **Negative-control demo (great for the "verifying correctness" part):**
  1. Run HermiT on FIBO + the Step 3 axioms. It passes silently.
  2. Add a one-line planted error, `ppl:Minor owl:disjointWith ppl:Person`, and
     run it again. HermiT reports `minor` *and* `emancipated minor` as
     unsatisfiable.

  Talking point: a silent pass only means something if you've seen the check
  fail. The second class shows the reasoner following the subClassOf chain.

  Command: `robot merge -i src/ontologies/fibo/fibo-people-merged.ttl -i src/axioms/fibo-people-step3.ttl [-i bad-axiom.ttl] reason --reasoner hermit`
- **"Trust but verify" theme:** the LLM proposes; symbolic tools check
  (lookup tables, the parent check, the reasoner, SHACL, SPARQL QC, CI).
- **Problems-and-fixes slide:** Protégé catalog, the omg.org 522, the
  `--annotate-defined-by` mislabeling, the dead API key.
- **Design-choice slide:** FIBO-only enrichment and the two bridge files, with
  reasons (§2).

---

## 9. Session log

- **Session 1:**
  - Set up the project-6 branch.
  - Hid the workflow doc and `.env` from git.
  - Downloaded FIBO, fixed the import problems, merged with ROBOT, chose
    `cco_merged.ttl`.
  - Committed Step 1 (fd689d3).
- **Session 2:**
  - Planned and wrote the Step 2 extraction script; committed (24a480c).
  - Decided on FIBO-only enrichment and the two bridge files.
  - Added Step 8 (QC/SHACL/CI) to the workflow.
  - Did 5 SPARQL lessons on the Step 2 queries.
- **Session 3 (2026-12-10):**
  - Planned Step 3 and rejected the CURIE design for a labels-only design.
  - Checked how much CCO is axiomatized; kept FIBO-only.
  - Installed packages; wrote and tested `step3_axioms.py`.
  - Fixed the dead API key.
  - `--limit 3` run.
  - Decided against extra named parents.
  - Started this notes file.
  - Full run: 53 definitions, 5 axioms, $0.33.
  - Cache re-run: 0 calls, identical files.
  - v2 prompt (property template plus a push for essential axioms): 8 axioms,
    much better property definitions, $0.40.
  - Found that person's fingerprint depends on the Step 4 "exactly 1" decision.
  - HermiT early check passed; a negative control with a planted error was
    caught (minor + emancipated minor unsatisfiable).
  - Gotcha: in Git Bash, `robot` isn't on the PATH, so the command printed
    nothing and returned exit 0, which looked like a pass. Run ROBOT from
    PowerShell (`C:\Users\ianre\Tools\robot.bat`).
