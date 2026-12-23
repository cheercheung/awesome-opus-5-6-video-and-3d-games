# Maintain the video prompt gallery

The English README is the editorial source. The [case data](../data/opus-5-6-usecase-curated.json) records source URLs, posting accounts, dates, prompt sources and the evidence type. [Content layout](../data/content-layout.json) records the case routes and media. The ten translated READMEs carry the same cards in the same category order. The data index keeps case numbers in ascending order. The layout lists the newest batch first within each category. The browser section links to four standalone games and to Glowmarch and Vesperwing, which already have numbered recordings. Play links never add a second entry to the case count.

## Choosing evidence

- Open the original source. Confirm the posting account, date and model claim. Record conflicting primary sources on the detail page.
- Distinguish what the original video shows from what the poster reports. Keep gameplay recordings, trailers, playable builds and 3D scene demos labeled by evidence.
- Use a short looping GIF cut from the original video for each README card. Store it under `images/previews/` and record its versioned GitHub raw URL in the content layout. Link a separate poster to the complete recording. Keep the original post and author on the detail page. When a recording comes from a post sharing another creator’s work, credit the original publisher and link the recording source separately. Source media and authored prompts retain their respective rights.
- Include a Prompt section when the creator has published the exact text. Preserve the original text, cite it, and state whether the entry contains a scoped excerpt such as the original brief. Use Demo when the complete relevant prompt text is unavailable.

## Linking cards and recordings

Titles and GIFs open the [model overview](https://evolink.ai/claude-opus-5-6) using this repository’s campaign tag. Keep the author and detail links in the caption. The detail link leads to a local page with playback, attribution and any published prompt.

For a new batch, commit the GIFs before referencing them in the layout so the raw URLs can use an immutable commit. Verify the hash suffix and animation frames. Check direct recordings for byte-range playback. Keep the 3D category and its links intact when adding only games and animations.

## Updating the gallery

1. Deduplicate by source post ID and by the work shown. Keep existing case IDs, slugs and anchors stable.
2. Update both JSON files, the [case index](../data/opus-5-6-usecase-curated.md), and the localized README galleries and details. Relative detail links must return to the matching language and case.
3. Keep three cards per row and reconcile each menu count against the cards in that category.
4. Run `git diff --check` and confirm that the gallery GIFs animate and the source links and full videos work. Compare all languages against the source inventory.
5. Check the live star count before changing Star History. The template adds it at 10 stars.

The gallery uses the Evolink Video Prompt Gallery template with a [local layout](../data/content-layout.json). The shared cover was generated with GPT and is committed in the repository.
