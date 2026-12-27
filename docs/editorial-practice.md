# Editorial practice and references

This page gives the scholarly basis for the bundled example profiles and the limits of each adaptation. The framework's purpose and scope are stated once, in the [Principles framework](principles-framework.md); a short orientation is in [Start here](start-here.md), which also introduces the two main profiles and explains that all bundled profiles are draft adaptations, not endorsements.

Neither main profile determines a universal quantity of detail. A documentary transcription can be economical or very detailed; a critical edition can preserve extensive documentary evidence and offer a readable performing view.

Bibliographic references are stored in [references.bib](../references.bib).
The citation keys below are also used in the profiles and [paper](../paper/paper.md).
This account distinguishes published practices from the implementation choices made for this framework.

## Terms and their limits

| Term | Meaning used here | Consequence for a profile |
|---|---|---|
| **Documentary** | The document, or a declared state of it, is the primary object represented. | Identify that document and state. Preserve its readings, including apparent errors; distinguish reading a difficult mark from changing what the source says. |
| **Diplomatic** | A documentary approach with especially close attention to the source's written forms and organisation. The precise conventions vary. | Specify which features are retained: the label alone does not promise every physical detail. |
| **Normalised transcription** | A transcription using declared regularisations of selected features. | Name the changes and their scope, and say whether original forms remain encoded or must be checked in the source. |
| **Critical edition** | An edition that evaluates evidence and takes responsibility for establishing, explaining and qualifying a text. | Document the sources, their relationships and authority, the reading decisions and alternatives. A single surviving source can still require critical editing. |
| **Urtext** | A stated editorial aim of presenting the composer's text or intentions as responsibly established from the evidence. | Define the intended historical version or stage. The term does not mean copying the autograph, and it does not by itself specify a digital apparatus or a complete preservation policy. |
| **Genetic edition** | An edition concerned with the development of a text through writing and revision. | Represent states, interventions and evidence for their relationships, including uncertain chronology. |
| **Performing edition or layer** | A presentation that supplies guidance or realisations for performance. | Attribute the additions and identify the underlying text; keep performer guidance distinguishable from documentary readings and critical emendations. |

The distinctions between transcription levels follow Driscoll's account of what information a transcription preserves or records.
Applying his framework to music is an adaptation: distinctions in notation cannot simply be classified as dispensable because a comparable typographic feature of prose is called an "accidental".
([Driscoll 2006](#ref-driscoll2006levels)) Grier treats editing as critical work informed by historical evidence and musical understanding; his discussion helps explain why a project needs an explicit purpose and accountable decisions rather than a general claim of neutrality.
([Grier 1996](#ref-grier1996Editing))

## How the example profiles relate to the literature

| Profile | Published basis | Adaptation made here |
|---|---|---|
| **Source-documentary — main** (`documentary-2026-11`) | Driscoll's feature-specific account of transcription; Beethovens Werkstatt's distinction between a source finding and an explicitly marked explanation. ([Driscoll 2006](#ref-driscoll2006levels); [Appel and Cox 2022](#ref-bw2022annotated)) | A practical source-preserving policy bound to MusicXML 4.0 and accompanying records. It retains source readings while defining limited presentation defaults and a way to record material the target cannot express. This is broader than "strictly diplomatic". |
| **Comprehensive critical — main** (`critical-2026-11`) | Grier's critical method; the Neue Mozart-Ausgabe's combination of broad source study and use by practising musicians; published Urtext accounts. ([Grier 1996](#ref-grier1996Editing); [NMA editorial principles](#ref-nmaEditorialPrinciples); [Henle, "What is Urtext?"](#ref-henleUrtext); [Bärenreiter, "Urtext"](#ref-baerenreiterUrtext)) | A detailed MEI edition with accountable evidence selection, structured alternatives and commentary. The profile also makes the scope and limitations of contextual and corpus evidence explicit. Those operational requirements are this framework's choices. |
| **Diplomatic — comparison** (`diplomatic-2026-11`) | Driscoll and the discussion of diplomatic transcription in Beethovens Werkstatt. ([Driscoll 2006](#ref-driscoll2006levels); [Appel and Cox 2023](#ref-bw2023diplomatic)) | A stricter documentary commitment, including source topography and linked images. It is not a claim that Beethovens Werkstatt advocates a universally sufficient, interpretation-free facsimile transcription. |
| **Genetic — comparison** (`genetic-2026-11`) | Beethovens Werkstatt's genetic textual criticism and cleartext views. ([Appel 2018](#ref-bwGenetic); [Appel 2022](#ref-bw2022cleartext)) | Textual states and revision processes become the principal output, rather than a single established reading. Uncertain sequence remains uncertain. |
| **Performing — comparison** (`performing-2026-11`) | Henle's separately identified performer fingerings and bowings; Ballin's Mozart song edition, with distinct ornament realisations based on historical treatises. ([Henle, "What is Urtext?"](#ref-henleUrtext); [Ballin, song-edition preface](#ref-ballinLieder)) | An attributed performance layer over a named source or edition. This makes a separate aim visible that is not implied by either main profile. It does not treat performers' additions as evidence of what the source originally contained. |
| **Pragmatic normalised transcription — comparison** (`sos-2026-11`) | The repository's earlier Scores of Scores proposal, with transcription-level terminology clarified by the literature. | Retains its identity as the local KRN-oriented proposal. Its more extensive normalisations distinguish it from the main documentary example. It is not a published scholarly school's profile. |
| **Limited correction — comparison** (`openscore-2026-11`) | An earlier draft reconstructing a limited policy of correcting only the most obvious mistakes. It is not tied to a cited source here. | Retains the existing draft for comparison. It is not a complete description of later OpenScore practice: the 2023 quartet paper explicitly describes broader interventions and reasoning. ([Gotham et al. 2023](#ref-openscoreQuartets2023)) |

These examples cover the distinct purposes represented in the sources surveyed here; they are not an exhaustive taxonomy of music editing.
Historical-critical projects can combine documentary, critical and genetic components.
Synoptic editions can prioritise juxtaposed versions without selecting one preferred text.
Reconstructions, arrangements, translations, analytical corpora, OMR reference data and other projects can declare different commitments using the same framework and extend its rule or feature inventory when necessary.

### Why there is no additional "Urtext" profile

The critical profile already accommodates an Urtext aim.
Henle's account makes source criticism and explanation of uncertain decisions central; Bärenreiter likewise connects the text with a critical commentary and practical use.
([Henle, "What is Urtext?"](#ref-henleUrtext); [Bärenreiter, "Urtext"](#ref-baerenreiterUrtext)) A separate profile would be useful if a project chose materially different commitments, for example one authorised historical version rather than a synthesis, or a deliberately selective apparatus.
Merely relabelling the same choices "Urtext" would add no information.

A transcription of a printed Urtext edition is documentary **with respect to that printed edition**.
It does not become a newly established Urtext simply because the source's title page says so.
Conversely, a critical edition can aim to represent a historically important version or reception state without claiming to recover a single final authorial intention.
The adopted profile must say what text is being established.

### Why Beethovens Werkstatt is not one "maximum fidelity" setting

Beethovens Werkstatt distinguishes documentary findings, explanatory interventions and reconstructed textual states.
Its annotated transcription preserves much of a document's arrangement while marking clarifications; it leaves erroneous pitches and durations uncorrected in that transcription.
([Appel and Cox 2022](#ref-bw2022annotated)) Its cleartext transcription selects a particular textual state and uses modern presentation, while linking the interpretation to the source.
([Appel 2022](#ref-bw2022cleartext)) Its genetic account investigates relationships between states and the process of composition, within the limits of the surviving evidence.
([Appel 2018](#ref-bwGenetic))

Accordingly, annotated documentary work can be specified within the documentary family, with stricter detail commitments when needed.
Cleartext is a possible view within a genetic project.
A separate genetic profile is necessary because reconstruction of development is a different purpose from either copying a source or establishing a usable critical reading.

## The practical boundary of "as close as reasonably possible"

The documentary example makes closeness assessable through its feature commitments.
It does not promise that MusicXML, MEI, KRN or a notation application will reproduce a PDF pixel for pixel.
For each relevant feature, a project specifies the musical or documentary information retained, its representation, permitted regularisation, and the record of any loss.

A useful distinction is between three kinds of recovery:

- **From encoded data:** a reading or original form is present as structured content, perhaps alongside a normalised or edited alternative.
- **From associated documentation:** an annotation or separate record records the original reading and location, but a reconstruction may require interpretation.
- **By returning to the source:** the project retains a stable reference or image link but has not encoded the feature itself.

These are different commitments.
A source image link permits inspection; it does not prove that the information has been transcribed.
A repeatable conversion also need not be reversible.
Normalisation may be documented as a general policy where the profile permits it, without recording every occurrence; TEI explicitly provides both globally described and locally marked approaches.
([TEI, normalisation](#ref-teiNormalization))

Destination defaults are bounded by the commitments.
A font or ordinary spacing default can be acceptable where it does not erase a required distinction.
Changing a beam grouping, an accidental's presence, a stem's voice-signalling role, or an unresolved attachment needs its declared treatment.
The application and relevant import/export settings belong in the project record, because a format specification does not determine all application behaviour.
MusicXML's `supports` mechanism addresses the ambiguity between absent information and information an encoding does not record; MuseScore documents settings that can change what is retained during transfer.
([MusicXML 4.0, supports](#ref-musicxml4Supports); [MuseScore interchange guidance](#ref-musescoreMusicXML))

## "All available evidence" as an editorial commitment

The critical profile calls for a reasoned survey of relevant evidence, including witnesses of the work, their dates and relationships, revisions, documentary testimony, notation and performance conventions, parallel passages and comparison with other works.
It does not require an editor to know every surviving document in the world or to wait indefinitely before publishing.
A release declares the search scope and cut-off date, known but inaccessible sources, exclusions and their reasons, and unresolved questions.

The distinction between **a witness to the edited work** and **contextual evidence** matters.
A different quartet can support an argument about notation or style without being a textual witness to this quartet.
Grier's account supplies the broad rationale for historical and stylistic judgement.
The following recording requirements are this framework's operational extension, not a claim that his book prescribes a database schema.
([Grier 1996](#ref-grier1996Editing))

For an argument such as the hypothetical "Mozart never does that in another quartet", record:

1.
The precise musical or notational claim, including the proposed competing readings.
2.
Which works, sources or editions were examined, their versions and the definition of a comparable case.
3.
Whether the inquiry was manual or computational, its method, and what material it could not inspect.
4.
The observations found, counterexamples and relevant differences of date, genre or context.
5.
Why these observations affect the present choice, how they relate to direct source evidence, and the remaining uncertainty.

"No instance was found in the inspected corpus" is an observation with a scope.
Treating it as a universal prohibition requires a further argument.
Several copies descended from the same source also do not supply independent votes.
A critical editor can prefer a contextually supported reading, or retain an unusual source reading, but should expose the reasoning rather than encode the preference as an observed fact.

Editorial use of parallels is established practice, with explicit cautions: the NMA keyboard-sonata foreword avoids blanket assimilation, and Ballin's song preface explains that differences may carry expressive significance.
([Plath and Rehm 1986](#ref-nmaKeyboardSonatas); [Ballin, song-edition preface](#ref-ballinLieder)) The framework therefore separates evidence, interpretation, decision and confidence instead of providing an automatic "majority" or "most typical" rule.

## A detailed edition that remains usable

MEI supplies separate mechanisms for variant readings, editorial interventions, genetic information and explanatory annotation.
The critical example uses `app`, `lem` and `rdg` for source alternatives; appropriate editorial markup for corrections, supplied or uncertain text; and `annot` for reasoning and commentary.
An annotation alone does not make alternative musical readings structurally recoverable.
([MEI 5.1, scholarly editing](#ref-mei5Scholarly); [MEI 5.1, annot](#ref-mei5Annot))

The full edition and its reading view serve different needs.
The edition retains the declared evidence and editorial record.
The reading view presents a chosen text with clear access to material qualifications and alternatives; a performing view can add attributable guidance.
MEI's header documents the encoding policy and sources, while facsimile links connect claims to images.
([MEI 5.1, metadata](#ref-mei5Metadata); [MEI 5.1, facsimiles](#ref-mei5Facsimiles)) The profile states which of these are required.
It does not assume that every renderer exposes everything in the encoded file, or that an export to another format carries the same commitments.

## Music-system translation and musical identity in MeloPresto

The free and open source [MeloPresto™ Music Project](#ref-meloAlpha) (www.MeloPresto.com) aims to do again what Guido d'Arezzo did a thousand years ago: radically accelerate music education by smartening-up its User Interface (UI). MeloPresto's proposed UI combines well-known UI elements — tonic solfa, easy transposition, an isomorphic button-field, and a button-field-aligned tonnetz & staff — in a new way, exposing tonal music's deep structure in a coherent manner. The MeloPresto Music System targets only two instruments: the one in your throat (voice) and the one in your pocket (smartphone) — the world's two most ubiquitous musical instruments.

### What survives a translation?

An editor translating an existing score into MeloPresto needs to distinguish the source reading from the analysis used to produce the new notation. For example, a passage may briefly emphasise a different tonic. Does the passage establish a new key? MeloPresto's [conversion procedure](#ref-meloSystem) for pre-analysed four-part vocal scores can record modulation, tonicisation, ambiguity or insufficient evidence, together with the musical reasoning and a separate decision about whether to change the tonal reference. An edition could retain the source, identify who or what made the decision and link it to the relevant passage. A performer could then follow the chosen reading while a reviewer could reconsider it.

### When the tuning carries the musical argument

In the syntonic temperament (extended meantone), MeloPresto represents an interval by counts of octaves and generating fifths. The major third, for example, spans four fifths less two octaves. With a 1,200-cent octave, it spans about 379 cents in 19 equal divisions of the octave and 480 cents in five. The written interval and [fingering](#ref-milne2007Invariant) can stay the same throughout a continuous change of tuning.

[MeloPresto's account of William Sethares' *C2ShiningC*](#ref-meloBends) illustrates how a sustained triad can create tension and release. As the tuning changes, the voices move by different amounts. A listener may hear a suspension resolve even though the player holds the same buttons. A timbre bend can also move the partials of the sound towards or away from alignment with the current tuning. A transcription retaining every note and duration could lose both gestures.

For such a passage, an editor should identify the evidence for each gesture, record its timing and distinguish a composer's instructions from a performer's choices or an analyst's reconstruction. [Melo-MusicXML v5](#ref-meloXml) provides linear and cubic Bézier curves for the generating interval. That field alone cannot recover a timbre bend. If the destination omits a gesture, identify the loss and link to the richer score, synthesis instructions or recording. The project's [exchange example](#ref-meloExchange) labels the conventional MusicXML export as lossy.

The [Tone Diamond](#ref-meloSystem) also supports 5-limit just intonation, using ratios whose prime factors are 2, 3 and 5. [MeloJISynth](#ref-meloJi) proposes additional performer-selected tuning maps including the ratio 7/4. When working across musical traditions, distinguish a ratio prescribed by a source, an interval measured in a performance and a tuning chosen to approximate it. Record the terminology and evidence for each within the tradition concerned.

## References and what they establish

The bibliography contains source and method references, while the existing `formats/sources.yaml` continues to hold the evidence for individual format-capability cells.
Both are necessary: an editorial publication can motivate a policy without proving an application's support for it.

| Reference | Relevant contribution | Limit of its use here |
|---|---|---|
| <a id="ref-driscoll2006levels"></a>[Driscoll, "Levels of transcription" (2006)](https://www.tei-c.org/Vault/ETE/Preview/driscoll.html) | Feature-specific documentary and normalised transcription levels. | Literary examples are adapted to music, not imported as identical distinctions. |
| <a id="ref-grier1996Editing"></a>[Grier, *The Critical Editing of Music* (1996), introduction](https://assets.cambridge.org/97805215/58631/excerpt/9780521558631_excerpt.pdf) | Critical judgement involving sources, history and musical style, especially p. 3. | The cited argument was verified in the publisher's excerpt; no claim is made to have extracted every rule in the book. |
| <a id="ref-gould2011BehindBars"></a>[Gould, *Behind Bars* (2011)](https://behindbarsnotation.co.uk/contents/) | Notation, score layout and part preparation. | An engraving convention does not itself authorise an editorial change to a source. |
| <a id="ref-bw2023diplomatic"></a><a id="ref-bw2022annotated"></a><a id="ref-bw2022cleartext"></a><a id="ref-bwGenetic"></a>[Beethovens Werkstatt: diplomatic](https://beethovens-werkstatt.de/glossar/diplomatische-transkription/1.0.1/), [annotated](https://beethovens-werkstatt.de/glossar/annotierte-transkription/1.0.0/), [cleartext](https://beethovens-werkstatt.de/glossar/cleartext-transkription/2.0.0/), [genetic](https://beethovens-werkstatt.de/glossar/genetische-textkritik/1.0.0/) | Versioned accounts of diplomatic, annotated, cleartext and genetic methods. | The example YAML profiles are adaptations; the glossary itself stresses situation-dependent methods. |
| <a id="ref-nmaEditorialPrinciples"></a><a id="ref-nmaKeyboardSonatas"></a>[NMA editorial principles](https://dme.mozarteum.at/DME/objs/pdf/nma_220_-24_-2_eng.pdf) and [keyboard-sonata foreword](https://dme.mozarteum.at/DME/objs/pdf/nma_196_-25_-3_eng.pdf) | Scholarly use of available sources alongside musicians' needs and critical commentary. | The cited volume witnesses the general principles; this framework does not reproduce the NMA's complete guidelines. |
| <a id="ref-henleUrtext"></a><a id="ref-baerenreiterUrtext"></a><a id="ref-baerenreiterScholarship"></a>[Henle](https://www.henle.de/us/urtext/) and [Bärenreiter](https://emag.baerenreiter.com/en/baerenreiter-urtext/), with its [further discussion](https://emag.baerenreiter.com/en/jubilaeum/with-great-music-no-stone-is-left-unturned/) | Publishers' explanations of Urtext, source evaluation, reporting and use. | They describe their own practices; neither establishes one universal definition binding all editors. |
| <a id="ref-ballinLieder"></a>[Ballin, Mozart song-edition preface](https://www.barenreiter.co.uk/prefaces/9790006502806_Innenansicht.pdf) | Cautious analogy and distinct, historically informed performance suggestions. | This is a concrete edition's practice, not a universal licence to regularise parallels. |
| <a id="ref-openscoreQuartets2023"></a>[OpenScore quartet paper (2023)](https://durham-repository.worktribe.com/output/1876229/the-openscore-string-quartet-corpus) | Describes broader editorial interventions and the reasoning for them. | It must not be collapsed into a policy of correcting only clear errors, and it does not document the earlier limited-correction draft. |
| <a id="ref-mei5Scholarly"></a><a id="ref-mei5Metadata"></a><a id="ref-mei5Annot"></a><a id="ref-mei5Facsimiles"></a>[MEI scholarly editing](https://music-encoding.org/guidelines/v5/content/scholarlyediting.html), [metadata](https://music-encoding.org/guidelines/v5/content/metadata.html), [`annot`](https://music-encoding.org/guidelines/v5/elements/annot.html) and [facsimiles](https://music-encoding.org/guidelines/v5/content/facsimilesrecordings.html) | Mechanisms for recording the edition's content and its account of evidence. | Encoding capacity does not guarantee editorial completeness or renderer/export behaviour. |
| <a id="ref-teiNormalization"></a><a id="ref-musicxml4Supports"></a><a id="ref-musescoreMusicXML"></a>[TEI normalisation](https://tei-c.org/release/doc/tei-p5-doc/en/html/ref-normalization.html), [MusicXML `supports`](https://www.w3.org/2021/06/musicxml40/musicxml-reference/elements/supports/) and [MuseScore interchange](https://handbook.musescore.org/en_gb/file-management/working-with-musicxml-files) | Declarations of normalisation, encoding coverage and application-dependent transfer. | A policy statement and a successful round trip are different kinds of evidence. |
| <a id="ref-meloAlpha"></a>[MeloPresto Alpha announcement](https://melopresto.com/press/alpha/) | The project’s own description of its educational aims and interface. | The announcement states an aim. Assessing learning outcomes requires separate evidence. |
| <a id="ref-meloSystem"></a>[MeloPresto software licences](https://github.com/MeloPresto-LLC/melopresto/blob/2703f85eae80fba0fbe26138dc3b5c0d0148f8c9/LICENSE), [conversion decisions](https://github.com/MeloPresto-LLC/melopresto/blob/2703f85eae80fba0fbe26138dc3b5c0d0148f8c9/tools/musicxml_to_melo/DECISION_CONTRACT.md) and [tuning core](https://github.com/MeloPresto-LLC/melopresto/blob/2703f85eae80fba0fbe26138dc3b5c0d0148f8c9/Libraries/melo/crates/dt-tuning/src/lib.rs) | Implementation of analytical decisions and pitch realisation. | A recorded decision still requires musical review. |
| <a id="ref-milne2007Invariant"></a>[Milne, Sethares and Plamondon (2007)](https://doi.org/10.1162/comj.2007.31.4.15) and <a id="ref-meloBends"></a>[MeloPresto on *C2ShiningC*](https://melopresto.com/blog/c2shiningc/) | Invariant fingering and a musical example of Dynamic Tonality. | The demonstration offers one interpretation of the perceived resolution. |
| <a id="ref-meloXml"></a>[Melo-MusicXML v5 schema](https://github.com/MeloPresto-LLC/melopresto/blob/2703f85eae80fba0fbe26138dc3b5c0d0148f8c9/notation/musicxml/schema/melo-v5.xsd) and <a id="ref-meloExchange"></a>[exchange example](https://github.com/MeloPresto-LLC/melopresto/tree/2703f85eae80fba0fbe26138dc3b5c0d0148f8c9/notation/examples) | A tuning trajectory and an example of deliberate information loss. | Project extensions and one specimen cannot establish general MusicXML round-trip support. |
| <a id="ref-meloJi"></a>[Plamondon, *Just Intonation in MeloPresto*](https://melopresto.com/papers/just-intonation-in-melopresto/) | Proposed notation and control of just ratios. | A design proposal for additional tuning maps. |

To add another literature-based profile, identify the materially different purpose or commitment, cite the relevant version or pages, and state what is documented and what the project proposes.
Keep the source account, YAML choices and worked examples aligned.
No single label substitutes for those choices.
