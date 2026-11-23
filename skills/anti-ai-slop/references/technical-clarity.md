# Technical clarity

Use this reference for technical explanations, procedures, READMEs, engineering
comments, and product instructions. In mixed documents, apply it to the passages
that explain a mechanism or ask someone to act. Preserve the voice of surrounding
prose and conversation.

This is an adaptation of selected writing principles from ASD-STE100 Issue 9,
Part 1. It is not a compliance profile or a replacement for the standard. The
[official STE overview](https://asd-ste100.org/about_STE.html) describes the full
standard and its controlled vocabulary.

## How to use it

Identify the reader's task and the facts, terminology, conditions, uncertainty,
and obligations that the source establishes. Apply the relevant edits below, then
compare the result with the source. Preserve the strength of words such as
"may," "should," "must," "only," and "unless," as well as quantities and action
order. When information is missing, flag the gap instead of supplying it.

These are judgment checks. They do not add linter rules, a new score, or mandatory
formatting. Retain contractions, natural sentence variation, useful technical
language, and passive constructions that fit the passage. Meaning and voice take
priority over a cosmetic improvement.

## 1. Keep names and states stable

**Look for:** Several labels for one concept, or a single label used for different
states.

**Edit:** Reuse the established technical name. Define a shorter name when needed,
then use it consistently. For stateful systems, preserve distinctions such as
queued, accepted, delivered, and completed.

**Example:** When the source establishes that both labels name the same process,
"The worker saves the draft. The assistant then checks it" becomes "The worker
saves the draft. The worker then checks it."

**Keep:** Different names for different components or states, official product
names, quoted text, and established technical terms. If identity is unclear, ask
whether the labels refer to the same thing.

**Review:** Can the reader track the same component and distinguish its states?

Basis: rules 1.11 and 9.4.

## 2. Put actions in verbs and identify responsibility

**Look for:** An action buried inside a noun phrase, or a sentence that leaves
responsibility unclear.

**Edit:** Use a direct verb. Name the actor when the source supplies it and the
reader needs to know who acts.

**Before:** The runner performs validation of the configuration.

**After:** The runner validates the configuration.

**Keep:** Passive voice when the actor is unknown or irrelevant, and nouns that
name actual objects or established processes. Do not invent an actor to make a
sentence active.

**Review:** Can the reader tell who does what, where that distinction matters?

Basis: rules 3.6 and 3.7, adapted to permit useful passive voice.

## 3. Explain relationships inside noun phrases

**Look for:** A chain of nouns whose relationship takes effort to decode.

**Edit:** Use a preposition or clause to make the intended relationship explicit.
If the source does not establish that relationship, flag the ambiguity.

**Before:** Review the session feedback delivery status report.

**After:** Review the report on the delivery status of session feedback.

**Keep:** Official technical names and familiar terms that the audience can read
without unpacking them. The example gives one intended reading, not a license to
guess at an ambiguous phrase. There is no fixed noun-count limit here.

**Review:** Could the modifiers attach in a different way and change the meaning?

Basis: rules 2.1 and 2.2, without their numeric restriction.

## 4. Resolve references without guessing

**Look for:** "This," "it," "they," or an omitted subject with competing references.

**Edit:** Repeat the relevant noun when its identity is established. If the source
does not identify it, request clarification.

**Before:** The server stores a draft and its feedback. It expires after a day.

**After:** Flag which item expires. Do not choose between the server, draft, and
feedback without source support.

**Keep:** Pronouns with clear references. Repeating every noun makes prose harder
to read and is not the goal.

**Review:** Is there more than one plausible referent, and does that affect what
the reader understands or does?

Basis: section 9, general recommendations GR-3 and GR-4.

## 5. Put necessary conditions before the action

**Look for:** A prerequisite or condition that appears after a command the reader
might already have started.

**Edit:** Move that condition before the action, preserving its logical force.

**Before:** Restart the server when the health check fails.

**After:** When the health check fails, restart the server.

**Keep:** The original condition and scope. "Only if" sets a necessary condition;
rewriting it as plain "if" can change the instruction. Do not invent a prerequisite
or make optional advice mandatory.

**Review:** Does the reader encounter each required condition before acting?

Basis: rule 5.4.

## 6. Separate work steps from supporting information

**Look for:** Sequential actions packed together, or a required action hidden in
a note or explanation.

**Edit:** Give sequential actions clear steps. Put required actions in the
procedure, with supporting explanations beside the relevant step.

**Before:** Save the configuration, run validation, and then deploy.

**After:**

1. Save the configuration.
2. Run validation.
3. Deploy.

**Keep:** Actions that must happen simultaneously or form one inseparable
operation. Preserve timing, dependencies, and required results. Do not manufacture
a stop condition that the source does not contain.

**Review:** Can the reader identify the required actions and their order?

Basis: rules 5.2, 5.3, and 5.5.

## 7. Build explanations in a readable order

**Look for:** Several topics competing in one paragraph, unexplained detail before
the subject is introduced, or an opening sentence that hides the paragraph's point.

**Edit:** Introduce the subject, then develop its behavior and relevant detail.
Give each paragraph a main topic. Reuse key terms to connect adjacent sentences.

**Before:** The cache refreshes every minute. Requests use this cache. The service
stores permissions in the cache.

**After:** The service stores permissions in a cache. Requests use this cache.
The cache refreshes every minute.

**Keep:** Narrative pacing, deliberate fragments, and longer sentences when they
help the reader. Avoid converting every passage into identical short statements.

**Review:** Do the paragraph openings give an accurate outline? Can the reader
follow each new detail from what came before?

Basis: rules 4.4, 6.1, 6.2, and 6.5.

## 8. Reconstruct awkward sentences and preserve their connections

**Look for:** A synonym swap that leaves the sentence awkward, or cuts that remove
a meaningful connection between statements.

**Edit:** Rebuild the sentence around its supported meaning. Keep connecting words
that express sequence, contrast, or cause supplied by the source.

**Before:** Perform a review of the configuration before deployment.

**After:** Review the configuration before you deploy.

**Keep:** Connectors such as "because," "but," and "as a result" when they carry a
supported relationship. Two adjacent facts do not establish causation; do not add
a causal connector just to make the passage flow.

**Review:** Did the edit preserve the relationship between the claims, as well as
the claims themselves?

Basis: rules 4.4, 6.2, and 9.1.

## Final check

Compare the source and edit for changes to actors, objects, states, conditions,
negation, obligations, uncertainty, quantities, timing, and causation. A shorter
sentence is not an improvement if it changes one of these.

Apply the checks more strongly to procedures and operational instructions.
For essays, short comments, and conversational prose, fix actual confusion while
retaining the writer's rhythm. In audit mode, quote the confusing passage,
explain the ambiguity, and suggest the smallest repair. A stylistic preference
alone is not a blocking finding.
