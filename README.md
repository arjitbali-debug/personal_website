# Arjit “AJ” Bali | Personal website

The [portfolio](https://arjitbali-debug.github.io/personal_website/) uses static HTML and CSS on GitHub Pages. Its three case studies cover active-filter motor drives, interleaved SiC/GaN power converters, and EV traction controls. The project pages and résumé and CV downloads use relative URLs.

Serve the repository root with `python3 -m http.server 8000` and open [localhost:8000](http://localhost:8000) to preview the site. GitHub Pages serves the root of the publishing branch. Keep `.nojekyll` and the existing URLs when updating the site. When the stylesheet changes, update its `?v=` value on the homepage and project pages so browsers fetch the matching revision.

## Figure credits

- Six-level GaN board, power-stage and dual-FOC diagrams, annotated top and bottom photographs, and measured phase currents from A. Bali and A. Stillwell’s APEC 2027 submission, Figs. 1–3, 5, and 7. The images were cropped or resized for the web. [Presentation listing](https://apec2027.eventscribe.net/fsPopup.asp?PresentationID=1919416&mode=presInfo).
- Early control validation setup and measured fundamental-current sharing from A. Bali and A. Stillwell, IEEE COMPEL 2026, Figs. 4 and 6. The images were cropped and resized for the web. [Publication listing](https://stillwell.ece.illinois.edu/research/publications/).
- Seven-level inverter prototype photograph via [Illinois CEME](https://ceme.ece.illinois.edu/projects/a-seven-level-interleaved-hybrid-active-neutral-point-clamped-converter-for-high-frequency-low-inductance-motors/).
- Seven-level inverter measurement setup, thermal image, and capacitor current plot from [Bali et al., IEEE Open Journal of Power Electronics](https://doi.org/10.1109/OJPEL.2025.3644673), Figs. 13, 22, and 23. Cropped or resized under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Portrait via the [Stillwell Power Group](https://stillwell.ece.illinois.edu/people/arjit-bali/).
- Geist is self-hosted. Its Open Font License is in `assets/fonts/`.
