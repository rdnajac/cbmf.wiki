# 🧬 cbmf

Efficient Bioinformatics Workflows for High-Throughput Sequence Analysis

## Abstract

The rapid expansion of next-generation sequencing technologies has led to an unprecedented
increase in data volume, presenting substantial challenges for bioinformatics, especially for
users who are not expert programmers. This project introduces a collection of Linux shell scripts
designed to address these challenges by significantly improving the efficiency of quality control,
alignment, and report generation tasks. These tools are engineered to manage diverse datasets and
scale effectively, offering fast, reliable, and scalable solutions for comprehensive bioinformatics
analysis. The suite of scripts not only enhances the accessibility of complex data processing but
also ensures high standards of reproducibility with minimal ongoing maintenance.
By providing a robust and user-friendly approach to handling the burgeoning data from high-
throughput sequencing, these tools represent a crucial advancement in bioinformatics infrastructure.

The vast and growing volume of next-generation sequencing data poses
significant challenges for bioinformatics, particularly in processing and
analysis for those who are not expert programmers. We introduce a suite of
automated shell scripts that significantly enhance the efficiency of quality
control, alignment, and report generation tasks. Designed to handle diverse
datasets and scale robustly, these tools leverage UNIX shell scripting to
provide fast, reliable, and scalable solutions for comprehensive bioinformatics
analysis.
The exponential increase in sequencing data volume due to technological advancements
demands efficient and scalable bioinformatic solutions.

This repository provides a suite of automated (shell) scripts that
streamline common bioinformatic tasks (quality control, alignment, and report generation)
while ensuring high standards of reproducibility with minimal ongoing maintenance.

<!-- High-throughput sequencing technologies have greatly increased the volume of -->
<!-- data generated in biological research\footnote{Deniz D, Ozgur A, Stallings CL. -->
<!--     Applications and Challenges of High Performance Computing in Biology: Parallel -->
<!--         Sequence Alignment. \textit{Int J Comput Biol Drug Des}. 2010;3(2):124-134. -->
<!--     \url{https://academic.oup.com/bib/article/15/3/390/186219}}. -->
<!--     This surge in data is primarily due to advancements in sequencing -->
<!--     technologies and the decreasing cost of sequencing, which have led t -->
<!--     o an exponential growth in the amount of data produced. Many datasets -->
<!--     remain underutilized due to the lack of accessible, automated tools that -->
<!--     can handle the complexity and scale of the data involved. This work introd -->
<!--     uces a suite of UNIX-based scripts that simplify the quality control, alignme -->
<!--     nt, and analysis of sequencing data. These tools are designed to be -->
<!--     practical, scalable, and adaptable, serving as a foundational component -->
<!--     for high-throughput data processing in bioinformatics. -->

## Documentation

> "Don't document the program; program the document."\
> — the internet

The markdown (`.md`) files in this repository and its wiki are written using
[GitHub Flavored Markdown \(GFM\)](https://github.github.com/gfm/),
a superset of the original [Markdown](https://daringfireball.net/projects/markdown/syntax),
a lightweight markup language with plain text formatting syntax.

> [!TIP]
> GFM gives us additional features like tables, footnotes, and alerts like this.

To write and maintain these documents, I use the following:

| Tool                                          | Description                      | Example                              |
| --------------------------------------------- | -------------------------------- | ------------------------------------ |
| [Vim](https://www.vim.org/)                   | text editor                      | `vim README.md`                      |
| [Prettier](https://prettier.io/)              | formats certain text-based files | `prettier --write **/*.md **/*.html` |
| [cspell](https://cspell.org/)                 | spell checks text files          | `npx cspell **/*.md`                 |
| [GitHub Copilot](https://copilot.github.com/) | AI-powered code completion       | `# TODO: the rest of the owl`        |

## Extra

Stuff that doesn't fit anywhere else but remains relevant.

- [Basic writing and formatting syntax](https://docs.github.com/en/github/writing-on-github/basic-writing-and-formatting-syntax).
- [About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [Art of README](https://github.com/hackergrrl/art-of-readme)
- [Write a Good Technical Report](https://ieeexplore.ieee.org/document/6448763)
- [Code Documentation](https://ieeexplore.ieee.org/abstract/document/5484109)
- [Semantic line breaks](https://sembr.org/)

> [!Tip]
> Read [instructions to authors](https://academic.oup.com/bioinformatics/pages/instructions_for_authors),
> get the template [here](https://www.overleaf.com/latex/templates/oup-general-template/ybpypwncdxyb),
> and review the [submission checklist](https://academic.oup.com/pages/authoring/journals/preparing_your_manuscript).

## Oxford University Press (OUP) Bioinformatics

Bioinformatics is an official journal of the
International Society for Computational Biology ([ISCB](https://www.iscb.org/).

> Announcement: Bioinformatics flipped to become a fully open
> access journal on 1st January 2023. Any new submissions or
> accepted manuscripts will publish under an OA license.
> All material published prior to 2023 is free to view, and all
> rights are reserved. Please find more details on our
> [Open Access page](https://academic.oup.com/bioinformatics/pages/open-access).

<!-- Thank you to my labmates in the Palomero Lab for their guidance and advice. -->
