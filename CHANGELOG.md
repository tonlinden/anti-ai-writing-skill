# Changelog

## v2.0

Added a third research basis: The Economist's July 2026 study of AI writing, which compared 55,940 sentences and 1.2m words across ChatGPT, Claude, Gemini and Grok, checked against Economist journalism, CNN, the *New York Times*, the *Washington Post*, and bestselling fiction from 1950 to 2022.

Every rule is now tagged with the source it came from and the year, so the perishable parts can be updated without disturbing the durable ones.

### Reversed

**Em dashes (rule 10).** v1 banned em dashes on the reasoning that AI overuses them. That is no longer true. ChatGPT now uses markedly fewer em dashes than human writers, having dropped sharply from earlier versions that used one in almost every sentence. Only Claude still exceeds the human rate.

The rule survives, but for a different reason and in softer form: use em dashes rarely, because readers have been trained to see them as an AI signature, not because a detector will catch you. The rule also gained a corollary that matters more than the ban. When you remove an em dash, replace it with other punctuation. Do not delete the punctuation and let the sentence run long. See rule 22.

**Vocabulary (rule 11).** The banned-word list from v1 has largely expired. Models no longer "delve," and the "tapestries" are gone. Rule 11 now carries two dated tiers: the 2025 list, kept because those words remain cliché even though they are no longer diagnostic, and a 2026 list of what models actually overuse now. The new offenders are harder to catch because they look ordinary: significant, increasingly, consequences, implications, framework.

### Added

- **Rule 19, Saxon over Latinate.** Word length (eight letters or more) was the cleanest single separator in the study. Traced back to Orwell's "pretentious diction," 1946.
- **Rule 20, kill nominalizations.** Verbs buried inside nouns: expansion, utilization, implementation.
- **Rule 21, cut scientific lingo from non-scientific copy.** Parameter, methodology, mechanism, variable.
- **Rule 22, punctuate more, not less.** Models use fewer commas and semicolons than humans and hardly any parentheses. The newer tell is too little punctuation.
- **Rule 23, vary sentence length hard.** Models run at roughly half to three-quarters of human sentence-length variation. The rhythm gives it away even when the sentences are individually fine.
- **Rule 24, watch "and."** The most overused word in AI writing, and the mechanism behind the long sentences.
- **Rule 25, retire "not X but Y."** Promoted out of the rule 11 phrase list, now that it has been measured directly. Claude and ChatGPT use it far more than any human corpus.

### Changed

- Rules 1 and 6 gained supporting data from the 2026 study.
- Rule 13 now covers quote *presence*, not just quote quality. Models barely quote anyone, which is a large part of why their punctuation is sparse.
- Added a `how_to_use` note and a dated `sources` block.

### Note on decay

Two rules reversed in twelve months. Models are trained on human writing and human feedback, so they absorb what people find impressive and shed what people flag. Any fixed list of banned words has a shelf life. The structural rules have held up better than the vocabulary ones, which is why the vocabulary lists are dated and the structural rules are not.

## v1.0

Initial release. Rules 1 through 10 from hands-on content work. Rules 11 through 18 from Russell, Karpinska & Iyyer (2025), arXiv:2501.15654.
