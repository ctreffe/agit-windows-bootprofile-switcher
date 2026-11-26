---
name: refine-text
description: Refine an existing text or selected passage using accessibility, precision, punch and concision. Invoke deliberately for numbered proposals or explicitly request a complete revised draft.
---

# Refine Text

Run only when the user deliberately invokes `$refine-text` or requests this
skill by name. Establish the selected text, purpose, intended audience and
output language. Use relevant authorized context from the whole document,
including definitions, neighboring passages and cross-references. Keep
proposals within the selected text. When missing context materially affects a
proposal, state the gap or clarify it before changing the meaning.

Use [DOCUMENTATION.md](../../../DOCUMENTATION.md). Preserve interface behavior,
exact identifiers, prerequisites, consequences and verification. Refer to
relevant authorized source for meaning when needed. Code review and operational
testing have their own workflows.

## Two passes and four criteria

1. **Establish meaning and emphasis.**
   - **Accessibility first.** Use the audience's actual prior knowledge. Explain
     key terms, necessary steps or reasoning at the point of need. Add context
     when the reader needs it. Give understanding priority when criteria compete.
   - **Precision.** Resolve ambiguity with exact words and consistent terms.
     Preserve who does what, scope, conditions, evidence and degree of certainty.
   - **Punch.** Bring the main point or action forward. Use concrete language and
     deliberate emphasis to make it stand out and stay with the reader. Adapt
     the effect to the text type and keep examples that make an idea memorable.
2. **Apply concision and recheck.**
   - **Concision.** Write as short as possible and as long as necessary for the
     audience and purpose. Remove repetition, digressions and details that do
     not serve the reader. Keep explanations, evidence, qualifiers, examples and
     steps that sustain understanding, precision or impact.
   - Recheck proposed wording in context. Restore needed details or revise the
     proposal if shortening weakens any of the first three criteria.

## Return proposals

- **Default.** Present four to six numbered proposals per round, with fewer
  when fewer meaningful changes remain. Number continuously. Give each proposal
  a locator or short original excerpt, replacement wording and a brief reason.
  Group changes that must be assessed together. Pause after each round for
  individual decisions and track acceptance and open points as you proceed.
- **On explicit request for a complete revised draft.** Run both passes and
  return one continuous revision of the selected text in place of the rounds.
  Use the document context even when the requested draft covers a passage.

Return the result as a proposal. Apply accepted changes to maintained sources
only when the user asks you to apply them. Recheck affected proposals when the
source changes.
