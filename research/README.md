# Research and maintenance

Reviewed December 31, 2026.

This index records additional references, what they contribute, and ideas that still need evaluation. The main guide remains [ANTI-SLOP.md](../ANTI-SLOP.md). The linked projects are not bundled dependencies, and linking does not imply endorsement or permission to copy their contents.

## Existing sources

| Project | Snapshot checked | Review |
| --- | --- | --- |
| [blader/humanizer](https://github.com/blader/humanizer) | [4440bf266fc1](https://github.com/blader/humanizer/commit/4440bf266fc1958ed52729e830c0c9139f6dbfc3) | Version 5.0.2 has more explicit audience, genre, author-position and uncertainty protections. Use its editorial judgment without importing its allowance to add facts beyond the supplied material. |
| [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | [000650b15698](https://github.com/petergyang/no-ai-slop/commit/000650b156983f5159695b441477f4e63b25dc85) | Still matches the existing source snapshot. |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | [8da1f030185b](https://github.com/hardikpandya/stop-slop/commit/8da1f030185bdfe8471220585162991eaeb970e9) | Still matches the existing source snapshot. |
| [berelevant-ai/slopless](https://github.com/berelevant-ai/slopless) | [abfe9b99021c](https://github.com/berelevant-ai/slopless/commit/abfe9b99021ccf6d4c1754dc7064364f730d6fb5) | Still matches the existing source snapshot. Useful optional mechanical comparison. |

## Related repositories

| Project | What to learn from it | How to use it here |
| --- | --- | --- |
| [Vale](https://github.com/vale-cli/vale) | [Markup-aware scopes](https://vale.sh/features/markup) separate prose from code and other syntax. | Reference for precise exclusions, configurable style checks and tests. Keep this repository's checker free of external dependencies. |
| [unslop](https://github.com/westonhancock/unslop) | Editing mistakes and legitimate usage receive explicit examples; review and rewrite are separate tasks. | Build paired examples that distinguish a weak sentence from an intentional choice. |
| [humanize-skill](https://github.com/ameenmo/humanize-skill) | Emphasizes preserving a writer's voice and rejects claims about authorship based on detector scores. | Reinforce the distinction between editing quality and detection. |
| [milock/humanizer](https://github.com/milock/humanizer) | Separates structural and vocabulary checks, with adjustments for genre and voice. | Compare its category design to the guide's editorial checks before adopting any new rules. |
| [proselint](https://github.com/amperser/proselint) | A general prose checker focused on usage and editorial advice. | Compare findings on a shared set of original passages; avoid importing redundant checks. |
| [write-good](https://github.com/btford/write-good) | A small English prose checker aimed at familiar writing problems. | Compare weak phrasing and redundancy checks, without assuming every passive construction or common phrase is wrong. |

No code or guide text from these additional projects is included. Confirm the applicable license and preserve required notices before copying anything.

## Evidence and editorial references

- [National Archives plain writing checklist](https://www.archives.gov/open/plain-writing/checklist.html): lead with the material that helps the audience understand or act, use appropriate vocabulary, and organize the piece for its reader.
- [CommonMark fenced code specification](https://spec.commonmark.org/0.31.2/#fenced-code-blocks): a reference for matching opening and closing fences without treating code as prose.
- [Kobak et al., Science Advances, 2025](https://doi.org/10.1126/sciadv.adt3813): studies vocabulary shifts in over 15 million biomedical abstracts. The results are useful as candidate signals, not universal language rules. A frequency change in one corpus cannot identify who wrote an individual article, and discipline-specific words may be necessary.

## Editorial additions from the baseline review

The guide now includes a reader and genre check, factual status distinctions, language that implies causation or intent without evidence, ranges that do not describe a genuine span, abstract noun piles, repeated section structure, and context-sensitive candidate words. The examples are fictional and establish their supporting facts separately. The aim is to retain useful details, exact wording, and factual uncertainty.

## Checker audit and next tests

These are findings from inspection of the checker at baseline commit `a68ae7ad545e6119b03974d078988ddc08394f27`. The first three findings were fixed in [PR #1](https://github.com/nlfineman/antislop/pull/1), with the Python test suite and CLI checks passing in [CI run 53029111961](https://github.com/nlfineman/antislop/actions/runs/53029111961). The remaining items are candidates for further work.

| Priority | Finding | Acceptance test |
| --- | --- | --- |
| Fixed | Fenced code currently toggles on any marker character and length; a shorter or different marker inside code may resume linting. Control comments inside code may also change lint state. | Different marker, shorter marker, marker followed by text, longer valid closer, and a control-comment string inside a fence. Verify the following prose still reports its correct line. |
| Fixed | The numeric range exception in the dash regex accepts a digit on either side rather than requiring digits on both sides. | A numeric range is allowed; an adjacent digit alone should not permit punctuation. |
| Fixed | Some fixed phrases already end with punctuation, then use a word boundary. A phrase followed by whitespace can escape the intended check. | Test each affected closer at the end of a sentence and before another sentence; preserve ordinary phrases in longer sentences. |
| 2 | Inline code, Markdown link targets and quotations are handled by short regexes. Nested parentheses, multiple backticks and multi-line quotes need more precise handling. | Create fixtures with nested links, quoted strings, wrapped speech and actual prose immediately after excluded text. Do not claim complete Markdown support. |
| 2 | Hard word checks can match exact organization names, literal uses, and technical vocabulary. | Build a false-positive corpus and test exact names and genuine terms alongside comparable generic filler. Change severity or scoping only when evidence supports it. |
| 2 | Fragment and repeated-opener checks use length and punctuation as substitutes for meaning. | Compare true sentence fragments to valid short sentences, names and acronyms, and intentional repetition. |
| 2 | Rules that inspect paragraph structure cannot reliably identify factual meaning or causal support through regex alone. | Keep semantic review in the guide and evaluate it with paired examples and a review checklist. |

## Maintenance procedure

1. Review the current main branch and open changes first.
2. Compare upstream revisions and new research with existing rules. Record a source link, observed revision when available, and the reason to adopt or decline a change.
3. For a new rule, include an original bad example, a supported rewrite, and a legitimate-use counterexample. Prefer a reviewer prompt when a regex cannot separate these cases.
4. Preserve facts, attribution, names, quotations, timing, meaning, and source links. Do not label a person or text as AI-written from style alone.
5. Run `python3 tools/test_slopcheck.py` and targeted CLI tests before changing checker behavior. Review changes to the guide and examples alongside the checks.
6. Keep updates small enough to review and reverse. Do not issue a new commit simply because another day passed.
7. Maintain a dated history of substantive changes and sources. Review the effects on existing users before removing or changing rule identifiers.

## Repository-wide reuse

The owner approved adding an explicit license on December 31, 2026. The original project code and documentation are now covered by the [MIT License](../LICENSE). The upstream source folders retain their individual copyright and license notices. Additional linked projects are not licensed by this repository. Future maintenance must retain attribution and respect applicable third-party terms.
