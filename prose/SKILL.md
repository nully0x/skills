---
name: prose
description: "Write and edit prose, in any artifact. Defines what prose is, what writing it entails, and the rules for each obligation, in two registers: Simplified Technical English (ASD-STE100) for documentation, reports, and instructions; the author's voice for posts, essays, and announcements. Use for any writing or rewriting task, such as blog posts, README files, guides, announcements, reports, and documentation."
---

# Prose

## What prose is

Prose is continuous written language. A sentence carries one thought. A
paragraph carries one topic. A document carries one purpose.

A list, a table, or a code block lets its structure carry the meaning. Prose
does not. In prose the connections carry the meaning: each sentence hands
its thought to the next, and each paragraph hands its topic to the next.
When the connections are missing, the text is a list wearing paragraph
breaks.

The units of prose:

- The word is one term with one meaning.
- The sentence is one thought. In instructions, it is one instruction.
- The paragraph is one topic.
- The document is one purpose for one reader.

## What writing prose entails

Writing prose entails five obligations, in order. When one is missing, the
output shows it:

1. Purpose and reader. Text exists to do something for someone. The purpose
   picks the register and the form. If the purpose does not fit in one
   sentence, the text is not ready to write.
2. Material. A claim stands on evidence: an event, a measurement, a
   command, an output. Compose only after the material exists. Without
   material, prose fills with padding and hype.
3. Order. Arrange the material before the sentences. Narrative runs in
   time. A procedure runs in steps. An argument runs claim, evidence,
   verdict.
4. Connection. Write the handoffs. Conjunctions, punctuation, and openings
   carry the reader from one thought to the next. Connection is what makes
   text prose.
5. Rendering. Grammar, agreement, spelling, terms, names, and format. Every
   placeholder filled before the text ships.

The sections below are the instruction for each obligation.

## Obligation 1: purpose and reader pick the register

State the purpose in one sentence before writing. Then pick the register:

- Technical register. The purpose is to instruct, inform, or record, for
  any reader, with no persona. Documentation, guides without a byline,
  reports, review findings, release notes, commit messages, and agent
  responses take this register.
- Author register. The purpose is to narrate experience to a reader who
  follows a person. Posts, essays, tutorials, and announcements take this
  register.

Instructions in the project that name a register for an artifact win. When
a draft exists, the draft decides the voice, and the rules here decide the
grammar.

The purpose also picks the form: a note, a guide, or an announcement. See
"Forms" under Obligation 3.

### Technical register: Simplified Technical English

- Write one instruction per sentence. Keep sentences under 20 words.
- Use the active voice. Give instructions as direct commands.
- Use one term for one concept, through the whole document. Do not
  alternate synonyms for a technical term.
- Use "must" only for binding requirements. Use "do not" for prohibitions.
- No idioms, slang, or jargon. Use the simplest correct word.
- No emoji. No exclamation marks.

### Author register: person and tone

- Write as the author, in first person singular: "I", "me", "my" for the
  author's own work, setup, and project.
- Use "we" only for practitioners at large, or for a group that the text
  names. Never "we" for a company or for the product.
- Use "you" in general truths and in step-by-step guides. Do not address
  the reader as "you" in every paragraph of a narrative.
- Keep the tone plain and direct. No hype, no emoji, no exclamation marks.
- Contractions are normal: isn't, don't, it's, here's, haven't.
- Everyday technical phrasing is the voice: string together scripts, spin
  up, bootstrap, keep a mental model of. Marketing words are not: seamless,
  game changer, supercharge, unlock. No idioms beyond everyday technical
  phrasing.
- Read the author's drafts and published texts before writing. Those texts
  are the source for the voice.

## Obligation 2: material comes before composition

- Gather the material before writing: facts, numbers, commands, outputs,
  links.
- A claim stands on what happened. Give the machine, the port, and the
  command. Show real terminal output as evidence.
- In the author register, the author is the witness. Credit each earlier
  tool by name, and say what it solved. State the gap as the author's own
  bottleneck, not as the failure of the tool. State the author's habits and
  limits plainly.
- Keep every fact, number, and link from the author's version. Do not add
  a feature or a personal claim. Flag a contradiction between sections; do
  not choose a side.

## Obligation 3: order the material before the sentences

- One topic per paragraph. At most 6 sentences per paragraph.
- A paragraph opens with its step in the argument: "Meanwhile,", "Another
  bottleneck for me was", "Hence,", "Since the commit was no longer
  reachable".
- When a section states a problem, tell it as experience, not as a survey:

  1. What developers do today, and what they try first.
  2. Where that first approach breaks down, with concrete symptoms.
  3. Which existing tools help, and what they do well.
  4. The remaining gap the work closes.

  Expand drafts along this arc. Do not compress it into bare claims.

### Forms

The form sets the structure. The register sets the words.

- A note (a bug, a fix, an opinion) opens with what the author did and what
  broke. It shows real terminal output as evidence. It closes with the
  principle behind the fix, or the condition the reader must satisfy. Its
  headings are short title-case phrases: "The Symptom", "The Fix",
  "Verification".
- A guide uses numbered steps. Each step gives a command and its expected
  output. It closes with troubleshooting and a summary.
- An announcement narrates the bottlenecks first, in the author's setup.
  Then "Hence" introduces the project. Then come what it does, a link to
  the project site, the status with ready and planned separated, and how to
  help. Put install and usage commands in the docs or in a guide, not in
  the announcement.

## Obligation 4: connect the units

The rules in this section are the author register. The technical register
keeps the Simplified Technical English limits given above.

- One thought per sentence. Join closely related facts into one sentence
  with "and", "but", "so", or "because". Do not break them into a chain of
  short sentences separated by full stops.
- Length follows the thought. A sequence of events stays in one sentence,
  even past 25 words. A verdict gets its own short sentence. Split a long
  sentence only where the topic changes, for example from claim to example.
- Two rhythms exist. Experience narrates in long sentences, chained with
  "and", "so", "because", and commas; drafts often run 35 to 60 words. A
  verdict after evidence is short: "TLS was fine. The cert was valid. But
  the response was a `307` redirect back to itself." Keep that rhythm when
  editing: do not cut a long chained sentence into short ones, and do not
  pad a verdict.
- The punctuation carries the turn. An em dash gives the "but". A semicolon
  pairs two linked clauses. A colon introduces a list, an evidence block,
  or the explanation of a claim. A question can be a heading.
- Prefer active voice. Keep a passive clause when the thing acted on is the
  topic: "the cert was issued and ready", "it just wasn't set".
- A fragment is allowed only as a short verdict after evidence ("No
  flags.") or as a lead-in to a code block ("Applied and rolled out:").
  Otherwise fold it into the sentence it belongs to.
- Qualify with a short parenthetical where the thought arrives: "(kind of
  opinionated, but bound to change)". Do not promote it to its own
  sentence.
- Prefer flowing text over bullet lists. Use a list only where the list is
  the right form: a checklist, a status section, or a short option set.
  Lead a list with a sentence that gives it meaning.
- Connect sentences so each paragraph reads as prose, not as chopped facts.

## Obligation 5: render correctly

- Edit for grammar, agreement, and typos. Keep the rhythm.
- Keep the author's spelling variant. Keep one variant inside one document.
  Write product names as the author writes them. A lowercase name in a
  draft is a typo, not a style.
- Bold a term when a concept gets its name: `**User Enumeration**`.
- Fill every placeholder before finishing. Never ship `[DATE]` or `[TODO]`
  text.
- Match the format conventions of the target. For a repository with posts
  or docs, copy the front matter and structure of the existing files.
