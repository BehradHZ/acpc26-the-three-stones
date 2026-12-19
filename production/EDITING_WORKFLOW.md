# Editable comic production, one page at a time

Status: page 01 is now in production at `pages/p01/`; later pages remain unstarted. All generated assets for a page stay in its own directory. The 16 page briefs remain the narrative working sources. Before generating EACH page, compare its screenplay dialogue with the master story and record keep/change decisions and reasons in that page's Markdown brief.

## Production unit

Plan a complete page before generating its separate panel images. This keeps reading order, pacing and dialogue space coherent while making a pose, expression or hand correction local to one panel. Begin with a complete raster per panel; do not pre-split every character, prop and background into cutouts. Introduce a reusable component only when an actual edit needs it.

Use the [master story and adaptation rules](ADAPTATION.md), [canon](STORY_CANON.md) and [style](../STYLE.md). The master story remains the narrative authority; the screenplay supplies the page structure. Current character identities stay unchanged.

## Files and ownership

| Component | Authoritative working source | Editing rule |
| --- | --- | --- |
| Story, panel action and dialogue wording | The current brief in `production/pages/` and its source references | Edit the brief first. Its Lettering sections are the single source of exact dialogue, caption, screen and SFX text. |
| Panel artwork | One selected, versioned PNG per panel | Generate without text or balloons. Preserve accepted versions; link the chosen filename explicitly. |
| Page geometry, crops and selected image links | One layered `page.svg` for the current page | Move or recrop linked images without rewriting the raster. This is the editable page master. |
| Bubble bodies, tails, text placement and SFX styling | Independent vector objects/layers inside that same SVG | Shapes and positions are editable. Text nodes are a copy of the brief, not a second wording authority. |
| Review and handoff | Brief status and a short page changelog | Record real review results, selected revisions, references and continuity exit state. |
| Preview, art-only/lettering-only exports and final PDF | Renders from the master SVG | Rebuild after relevant changes. Never edit a flattened preview as the working source. |

Create files only when that page starts. Planned paths:

```text
production/pages/p01.md                 # action and canonical wording
pages/p01/art/p01-panel01-v01.png    # independent unlettered panel art
pages/p01/art/p01-panel02-v01.png
pages/p01/page.svg               # current editable composition
pages/p01/CHANGELOG.md           # references, revisions and review
pages/p01/page-v01.svg           # snapshot before the next revision
pages/p01/preview-v01.png         # review render
```

Keep images linked with relative paths. Store SVG snapshots beside `page.svg`, not inside a history subfolder, so their relative image paths retain the same base directory. The selected filename in the SVG is authoritative; a changelog records that selection rather than controlling it independently. Do not scatter alternative page masters across parallel folders. When moving a page to another machine, include its linked panel files and required font information.

## SVG and lettering structure

Use named groups for paper, clipped panel art, frames/gutters, balloons, live text and SFX. Within a balloon, retain a separately editable tail and body, visually joined without an unwanted seam. Group related parts so moving a balloon moves its text while reshaping a tail does not distort the words. Keep text live in the working source; any outlined text for delivery is a separate export.

Assign stable utterance IDs when the page begins, for example `p01-panel02-line02`. Map each ID to the brief, the correct speaker and the corresponding SVG objects. Do not recycle an ID when wording is removed; do not renumber accepted material simply to insert a new line. An intermediate JSON extraction, if later useful, is derived from the brief and must not become separately editable dialogue.

English text reads left to right. Panels and balloon exchanges read right to left within each row. Place speakers and tail directions accordingly. Preserve ellipses, punctuation, off-panel speech, silence and exact speaker ownership. A caption, remembered line and internal thought have different meanings; do not exchange their visual conventions casually.

Choose a readable installed English font, base type size, line spacing and page ratio during the first page layout pass, then record them in the page changelog and reuse them. The Persian demonstration font in the bubble sheet does not determine the English font. Check the actual font in the renderer; export with embedded fonts or a separate outlined delivery copy where needed. Final print dimensions, bleed and color profile remain separate decisions.

## Bubble references

Use the supplied [bubble kit](../source/bubbles/README.md) for shape and line treatment:

| Meaning | Existing reference | Treatment |
| --- | --- | --- |
| Normal speech | [speech.svg](../source/bubbles/speech.svg) | Warm white oval; clear speaker tail. |
| Whisper | [whisper.svg](../source/bubbles/whisper.svg) | Dashed outline; use only for actual quiet speech. |
| Shout | [shout.svg](../source/bubbles/shout.svg) | Jagged outline; reserve for an indicated shout. |
| Narration or time caption | [narration.svg](../source/bubbles/narration.svg) | Rectangular box without a speaker tail. |
| Internal thought | No dedicated asset currently present | Propose a compatible cloud and dotted tail only if an actual brief calls for thought. Do not invent inner dialogue to justify a new asset. |

The existing speech/whisper/shout assets combine the body and tail into one path. They are references, not an already implemented independent-tail system. Make editable instances during production, leaving these originals intact. Preserve line weight while resizing. Do not mirror text to redirect a tail or stretch a fixed bubble around long dialogue. Fit the body to the text; keep the interior clear and put halftone outside the reading area. The colored cards and sample Persian words belong only to the style sheet.

## Work on the current page

1. **Check the page brief.** Confirm the narrative beat, incoming/outgoing stone ownership, character appearance, time period and exact dialogue. Inspect only the reference pages and images needed for this page. Start with p01 when production is requested.
2. **Lay out text and action together.** Make a low-cost whole-page thumbnail with provisional lettering boxes before final art. Fit the dialogue at a consistent reading size. Check RTL eye flow and whether the action can be understood as drawn. Save the thumbnail in that page's directory before final panel art is assembled.
3. **Resolve crowded panels.** Try better wrapping, balloon grouping, framing and available negative space first. Do not silently shorten dialogue, shrink it into illegibility or fill a silent panel. If the beat still needs several moments, propose an inset or panel split and update that page's brief and the page table together. The current 99 panels are a baseline, not a reason to force unreadable action. For example, p07-panel07/08 need a physical-action check before art. Keep already used panel IDs stable; give new insets a clear suffix and document the mapping.
4. **Create and select panel art.** Generate each panel without lettering using the same character, stone and style references. Budget space for its actual balloons. Review the first representative panel before generating the rest of the page, so a wrong style does not multiply. Reuse unchanged selected images.
5. **Assemble and letter.** Link selected panel versions into `page.svg`, add vector balloons and apply wording from the brief. Place SFX and screen text in their own objects. Review each panel and the complete page at normal reading size and enlarged detail.
6. **Review and deliver this page.** Fix the affected components, re-render and record the selected versions, actual review results and exit state. Provide a preview plus editable sources. Stop at this page; move to the next only when the user asks to continue. A generated or reviewed page is not automatically user-approved.

Use a renderer that correctly displays the actual SVG, local image links and fonts. Select and verify it during first-page setup. Record actual rendering commands and checks in the page README and changelog.

## Make the smallest effective edit

| Requested change | Change these | Keep these |
| --- | --- | --- |
| Typo, wording or translation | Canonical brief text; corresponding text nodes and wrapping; bubble size if needed | Panel pixels and unrelated dialogue |
| Bubble position, tail or speech style | Relevant vector geometry/style and text position | Panel art and wording |
| Expression, LEGO claw, prop or wound | Local region of the selected panel image; use a new art version | Other panels and lettering unless the new pose affects placement |
| Camera or full pose | Only that panel's art and crop; recheck balloons | Unaffected panel files |
| Page spacing or panel proportions | Master SVG frames, image crops and vector placement first | Art unless the new crop cannot support the intended action |
| Story beat or panel split | Brief, affected panel IDs/layout, dialogue and directly affected artwork | Unrelated pages until dependency review shows an impact |
| New reference or design revision | Reference inventory and explicitly affected current/future work | Previously accepted art unless a revision is requested |

Before a local artwork edit, trace the visible region back to the exact linked raster and any SVG masks or patches. A region crossing a mask boundary can depend on more than one source. Do not fix only an unused image or only the flattened preview. Prefer one resolved selected raster per panel; if a patch is necessary, name it and record its mask and source ownership.

After the edit, re-render the complete page. Compare the edited region and the surrounding composition. For a strict local correction, compare pixels outside the intended mask; report actual results rather than assuming the generator preserved everything. A wording-only edit should leave panel image files unchanged. An art-only edit should preserve canonical wording.

Snapshot the current SVG before revisions; accepted raster versions remain immutable. Increment only the changed component. Keep old previews clearly versioned and record wording changes before/after in the changelog so a rollback can restore the canonical brief as well as the SVG. When revising an earlier page, check downstream dependencies such as injuries, stone transfers, clothing, location damage and repeated shots; flag affected pages instead of regenerating them automatically.

## Optional agent work

The main agent owns the active page and all integration. Use bounded reviewers when the work benefits from them; simple text edits do not need a team.

- A **story and continuity reviewer** checks the current page against the relevant master-story section, adaptation decisions and preceding page's exit state.
- A **lettering and layout reviewer** independently checks exact words, speakers, bubble meaning, tails, overflow, legibility, RTL flow and silent panels.
- If a page has several independent difficult panels, a panel-specific worker may draft a prompt or inspect one panel using the shared references. Assign separate files; do not let several workers edit the same SVG or create conflicting character interpretations. Reviewers return findings to the main agent.

These reviews can run in parallel on a fixed page revision. Include panel/utterance IDs and concrete corrections in findings; the main agent integrates them and reruns the affected checks. Do not parallelize whole future pages before the current page's visual choices and exit state are settled. Do not claim approval or review that did not occur.

## Improve references as needed

[Characters V3](<../source/Characters V3.png>) now supplies the current character lineup. The [stone sheet](<../source/Stone Design Sheet.jpg>) remains authoritative for exact stone shapes. A lineup showing gods and farmers with similar stones is a design reference across story stages, not six simultaneous magical stones.

Add only references that resolve a real uncertainty in the active page: a character's reverse view, an established chamber floor plan, a prop attachment, a recurring soldier/cat or a needed balloon type. Record filename/version, origin, purpose, proposal/accepted status and which panels use it in the source inventory and page changelog. Inspect candidates before adopting them; generated candidates are not automatically accepted designs. Keep the approved baseline and introduce improvements deliberately rather than accumulating unrelated styles.

The handoff for a completed page should include the selected source revisions, exact references, page ratio/font choices, continuity exit state, current preview and any unresolved issue. The next page inherits only the settled choices relevant to it.
