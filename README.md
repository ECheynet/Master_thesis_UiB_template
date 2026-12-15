# LaTeX template for a master's thesis at UiB

**Developed by Etienne Cheynet**

[Preview the template (PDF)](UiB_Master_B5.pdf) · [Open the main LaTeX file](UiB_Master_B5.tex) · [Citation information](CITATION.cff)

This template is for students writing a master's thesis as a monograph at the University of Bergen (UiB). It includes six chapters, an editable visual abstract and two appendices. The default page size is **ISO B5 (176 × 250 mm)**. A4 is also available.

This is an independent template. Check your programme’s requirements before submission.

## Get started in Overleaf

1. Download the repository using **Code → Download ZIP**.
2. In Overleaf, choose **New Project → Upload Project** and upload the ZIP. Set `UiB_Master_B5.tex` as the main document and select **pdfLaTeX**. Compile once before editing.
3. In [UiB_Master_B5.tex](UiB_Master_B5.tex), enter your name, thesis title, optional subtitle, degree and year. Leave `\ThesisSubtitle` empty if you have no subtitle.
4. Enter the research questions in [questions.tex](texFiles/questions.tex). Start with [the introduction](texFiles/1-introduction.tex) and replace the grey prompts, including the surrounding `\placeholder{...}` commands, with your own text.

## Compile locally

Use a recent TeX distribution with `latexmk`, pdfLaTeX, BibTeX and Norwegian language support. The [settings file](texFiles/settings.tex) lists the packages used by the template, including `apacite`, `siunitx` (v3), TikZ and PGFPlots.

Extract the ZIP and run the following command in the directory containing `UiB_Master_B5.tex`.

```sh
latexmk -pdf -jobname=thesis UiB_Master_B5.tex
```

The `-jobname=thesis` option saves your work as `thesis.pdf` and keeps the original preview intact. Without this option, a local build overwrites `UiB_Master_B5.pdf`.

## Write the thesis

| Task | Where to start |
| --- | --- |
| Prepare the front matter | [Acknowledgements](texFiles/acknowledgements.tex), [English abstract](texFiles/abstract.tex), [Norwegian abstract](texFiles/sammendrag.tex), [AI declaration](texFiles/ai-declaration.tex) and [symbols and abbreviations](texFiles/notation.tex) |
| Edit the questions and diagram | [Introduction](texFiles/1-introduction.tex), [research questions](texFiles/questions.tex) and [TikZ visual abstract](texFiles/visual-abstract.tex) |
| Edit equations, citations and figures | [Scientific background](texFiles/2-background.tex), [photograph example](texFiles/figure-example.tex) and [bibliography](references.bib) |
| Describe the study | [Data and methods](texFiles/3-methods.tex) |
| Describe, interpret and discuss the results | [Results](texFiles/4-results.tex), [PGFPlots example](texFiles/plot-example.tex) and [synthetic data](figures/forecast-errors.csv) |
| Evaluate the study as a whole | [Critical reflection](texFiles/5-critical-reflection.tex) |
| Answer the research questions | [Conclusions and future work](texFiles/6-conclusions.tex) |
| Edit the appendices | [Code and data availability](texFiles/appendix.tex) and [submission checklist](texFiles/checklist.tex) |

Replace the example text, photograph, plot and table with your own material. Add sources to [references.bib](references.bib). The template uses BibTeX and `apacite` with the `natbibapa` option. Use `\citet{Hotaling2020}` for “Hotaling (2020)” and `\citep{Hotaling2020}` for “(Hotaling, 2020)”.

## Configure the research questions

[questions.tex](texFiles/questions.tex) defines the main question and two sub-questions. The introduction and conclusions use the same definitions. To use one sub-question, leave the second definition empty.

```latex
\newcommand{\QuestionTwo}{}
```

This also removes the second branch of the visual abstract. Edit the short labels in `questions.tex` and the remaining boxes in [visual-abstract.tex](texFiles/visual-abstract.tex).

## Page size and optional material

Use [UiB_Master_B5.tex](UiB_Master_B5.tex) for both paper sizes. To switch formats, change `\PaperSize` at the top of the file and recompile from scratch.

| Format | Page size | Setting |
| --- | --- | --- |
| ISO B5 (default) | 176 × 250 mm | `\newcommand{\PaperSize}{B5}` |
| A4 | 210 × 297 mm | `\newcommand{\PaperSize}{A4}` |

Both formats use a single-sided layout with a title page. ISO B5 uses 25 mm margins and A4 uses 40 mm margins.

| Option in `UiB_Master_B5.tex` | Include | Omit |
| --- | --- | --- |
| Programme, department and faculty | `\ShowProgrammetrue` | `\ShowProgrammefalse` (default) |
| Visual abstract | `\VisualAbstracttrue` (default) | `\VisualAbstractfalse` |
| Submission checklist appendix | `\ShowChecklisttrue` (default) | `\ShowChecklistfalse` |

The optional programme details are set up for the Master's Programme in Energy at the Geophysical Institute. Edit them to match your programme before enabling them.

To include the list of symbols and abbreviations, the list of figures or the list of tables, uncomment the corresponding lines below `\tableofcontents` in `UiB_Master_B5.tex`.

## Citation, licence and credits

Etienne Cheynet developed this template. To cite it, use **Cite this repository** or [CITATION.cff](CITATION.cff). The template is distributed under the [BSD 3-Clause licence](LICENSE).

The seal belongs to the University of Bergen. The [example photograph](figures/dragonSpaceship.jpg) is by ESA/A. Gerst, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:SpaceX_Dragon_16_-_3.jpg), licensed under [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) and resized for this template.
