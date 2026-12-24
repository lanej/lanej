# Profile artwork

The profile uses [Sage Midnight](https://github.com/lanej/sage-midnight) swatches and existing project identities, not new project logos. `profile.svg` and `sage-midnight.svg` are palette compositions. `studio-suite.svg` lays out the original Studio lockup and companion vectors without changing their geometry or fills; SVG IDs are namespaced to avoid collisions, and embedded source notices are retained. `charmed.svg` wraps the original talisman in the dark surface and sets its documented Sage accent.

The source blob IDs below record the exact versions used for this refresh. The PNGs and Wirelit SVG are copied unchanged. Refresh from the canonical repositories when an identity changes.

| Artwork | Original | Source blob |
| --- | --- | --- |
| lockup | [studio/indie/docs/brand/studio-lockup-midnight.svg](https://github.com/lanej/studio/blob/main/indie/docs/brand/studio-lockup-midnight.svg) | `2416340a12b425cfa7782278a95bf0b2aaaf49b1` |
| Indie | [studio/indie/docs/brand/indie-mark.svg](https://github.com/lanej/studio/blob/main/indie/docs/brand/indie-mark.svg) | `952a897fcfeaae451be8df793ccc61fe07fade92` |
| Morris | [studio/indie/docs/brand/morris-mark.svg](https://github.com/lanej/studio/blob/main/indie/docs/brand/morris-mark.svg) | `7f6802eb8efd2f7937cd76f83e7c7e73fee3abcb` |
| Producer | [studio/producer/docs/brand/producer-mark.svg](https://github.com/lanej/studio/blob/main/producer/docs/brand/producer-mark.svg) | `e39a82c005e0d787061942f4b7a1ad5eac7b967d` |
| Stagehand | [studio/stagehand/docs/brand/stagehand-mark.svg](https://github.com/lanej/studio/blob/main/stagehand/docs/brand/stagehand-mark.svg) | `2cfb2c441c991e57ea53be2bf9e9ac605b026491` |
| Copydesk | [studio/copydesk/docs/brand/copydesk-mark.svg](https://github.com/lanej/studio/blob/main/copydesk/docs/brand/copydesk-mark.svg) | `455a1b79104e1636273afdf507e7a77e65fa5be7` |
| Publisher | [studio/publisher/docs/brand/publisher-mark.svg](https://github.com/lanej/studio/blob/main/publisher/docs/brand/publisher-mark.svg) | `b819788e9bc861c4bdcc575e8091f6a0db327415` |
| Charmed | [charmed/workbench/site/mark.svg](https://github.com/lanej/charmed/blob/main/workbench/site/mark.svg) | `0f5a286842095cb1eb3027d912a549e3181a178d` |
| Wirelit | [lanej.github.com/static/logos/projects/wirelit.svg](https://github.com/lanej/lanej.github.com/blob/master/static/logos/projects/wirelit.svg) | `f1eeba313121d0c00a2a5855576619d3f280b541` |
| Dotfiles | [lanej.github.com/static/logos/projects/dotfiles.png](https://github.com/lanej/lanej.github.com/blob/master/static/logos/projects/dotfiles.png) | `f7b328689796fe19ed9b2f8492bfc8b7d93c1873` |
| Viewrule | [lanej.github.com/static/logos/projects/viewrule.png](https://github.com/lanej/lanej.github.com/blob/master/static/logos/projects/viewrule.png) | `1898d24e6180dd1030595c0ca3151e50b2f009bf` |

## Profile lockups

The `lockup-*.svg` compositions retain each original mark and its colors, using Sage Midnight typography and framing. The two raster marks are embedded as PNG data in their SVG lockups, rather than fetched externally at render time. The Studio companion grid uses three columns and two rows to preserve legibility at phone widths. The README uses native Markdown image links outside of tables and keeps text links as a fallback when images are disabled.
