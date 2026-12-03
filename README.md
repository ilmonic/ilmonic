# 1. Overview
The vault's entire existence is the sustenance of an efficient and effective ecosystem for  **knowledge synthesis**. *(with the definition of synthesis painstakingly updated over time)*

If at any point it failed to serves such purpose, the vault's architecture demands urgent axiomatic refactoring.

In this documentation, I present a synopsis the Ilmonic's architecture. 
# 2. Objectives
The **synthesis** and **publish** of authenticated and insightful Islamic knowledge.
# 3. Principles

One principle that rules all else on Ilmon's Vault:
1. [**Notes Over App**](https://stephango.com/file-over-app): Also known as Identity Within. Diligently advocated for by the owner of Obsidian, Kepano.

In working towards both objectives mentioned above, the notes will have to be:
2. **Low Entropy**: Minimal yet Scalable, Modular yet Cohesive, Systematic yet fully Pragmatic.
3. **Polished Sophistication**: Elegant, Eloquent and Tasteful. *(purely enjoyment purposes)*
4. **Luhmann's Zettlekasten System**: Implementing literature and permanent notes. A system proving itself over and over again.
5. **Rigorous Provenance**: All claims are Scrupulously cited and instantly verifiable. With "**References**" having their own established ecosystems *(`Marājiʿ`)*.
6. No AI: The most definitive and crucial of rules. Everything in this vault is by the hand and through the contemplation of raw *(and pretty)* human.
# 4. Structure

All non-reference notes are in the root.
All reference notes are in `Marājiʿ/`.
All non-notes are in `Arkhīf/`.

| Folder     | Arabic | Meaning    | Holds                                                                                                              |
| ---------- | ------ | ---------- | ------------------------------------------------------------------------------------------------------------------ |
| `Arkhīf/`  | أرشيف  | archive    | Everything that is embedded in a note.<br>Contains `Iṣdārāt/`, `Lawḥāt/`, `Murfaqāt/`, `Qawālib/` and `Sijillāt/`. |
| `Marājiʿ/` | مراجع  | references | Markdown notes about one specific work, person, concept, domain or scripture                                       |

> `Arkhīf` contains all that's excluded from search. But serves in the publication `Iṣdārāt`, organization `Lawḥāt`, embedding `Murfaqāt`, creation `Qawālib` and querying `Sijillāt` of the notes and their references.

Principle #1 only governs notes, meaning `Arkhīf` alone has subfolders:

| Subfolder          | Arabic  | Meaning     | Holds                                                                         |
| ------------------ | ------- | ----------- | ----------------------------------------------------------------------------- |
| `Arkhīf/Iṣdārāt/`  | إصدارات | releases    | One folder per posted carousel with its slides.                               |
| `Arkhīf/Murfaqāt/` | مرفقات  | attachments | Anything embedded in a note that is not a note: images, voice notes, drawings |
| `Arkhīf/Qawālib/`  | قوالب   | templates   | The Templates plugin's source folder. Holds no vault content                  |
| `Arkhīf/Sijillāt/` | سجلات   | records     | The Obsidian bases  *(`.base` files)*                                         |
| `Arkhīf/Lawḥāt/`   | لوحات   | boards      | The Obsidian canvases  *(`.canvas` files)*                                    |

# 5. Entities

| Note Type \ Subject Type | `subjectType/book`                                               | `subjectType/author`                                  | `subjectType/field` |
| ------------------------ | ---------------------------------------------------------------- | ----------------------------------------------------- | ------------------- |
| `noteType/reference`     | [[Arkhīf/Qawālib/zotlit-profile.default\|Zotero Book Reference]] | [[Arkhīf/Qawālib/Author Reference\|Author Reference]] | Not defined yet.    |
| `noteType/literature`    | [[Arkhīf/Qawālib/Book Literature\|Book Literature]]              | Not defined yet.                                      | Not defined yet.    |
| `noteType/permanent`     |                                                                  |                                                       |                     |
# 6. Relations


#  7. Workflow
## Reading Workflow
I spent way too much time contemplating the flow of reading, one of the most straightforward actions to ever be, if not the agonizing tradeoff between the reading of:
1. The original Arabic where you tap into the Author's own raw articulation and choice of words in his depiction of his thoughts. An advantage I will murder people for :D 
2. The translated English where I find easy to follow shapes of arguments obliged by the childlike unsophistication of the almighty English language.

| Comparison | English                                                                                                                                | Arabic                                                                 |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Good       | Easy to follow and thus faster reading, Ready made scholarly translation with correct terminologies, Instant conversions unto content. | The absolutely definition of a mind-boggling yet elegant perfection.   |
| Bad        | Foreign unwelcomed intermediation in my understanding of the author's intended meaning (lost/added meaning)                            | More work and will check the translations either ways *(for content)*. |

After spending this initial week *(Nov 1-6th)* sparsely thinking about it. The final version of the flow would be:
1. I read original for my own utter amusement and self-actualization :D
2. I take janky notes in English for what I think with no interventions from translations *(it's weird but reading translations affect how I initially thought about the original text which I despise)*
The first two steps enclose the "Reading"/"Capturing" process. But reading as an action doesn't end here.
3. Once starting to "Organize" *(the next step of [[CODE]])*, I will be **coupling** the citations in Arabic to their place in the English citation on Zotero, as well as refine the notes previously taken.
The organization on step 3 allows for a **grappling** with earlier insights, an immaculate stepping stone for step 4.
4. "Distillation" of the chapter unto a literature notes.
5. "Expression" will then proceed with a translation into a visual medium.

How elegant is that?

## Writing Workflow (outdated in someway, will update later)
[[The Calamity Of Aberrated Cogitation]] expanded on thinking as a risky endeavor regardless of its esoteric pursuits.
And in those intimidation and warnings surrounding the writing process, I've found constraints, anti-definitions *(and what writing shouldn't be)* and guardrails directing me towards a simplistic minimal yet extremely delegent writing flow:
1. The reading and careful **understanding** of what is **meant** of the words read.
2. The **precise** reformulation of said words, or the exact transmissions of them.
Number 1 and 2 are the literature flow, the most straightforward.
3. The synthesis, and careful when I say synthesis as it underlies many dangers so here is a redefinition: In synthesis you use the pre-existing building blocs from number 1 and 2 in constructing a flow of them. A flow that is captivating and insightful.
## Production Workflow

Never done anything yet...

