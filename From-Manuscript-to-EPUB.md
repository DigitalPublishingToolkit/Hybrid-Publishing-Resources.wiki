The conversion form a manuscript to EPUB it is a step by step process, that consists on:
* editing the manuscript according to the INC style guide
* converting the manuscript files to Markdown files.
* compiling all the Markdown files into a single *compound* Markdown file



## Compiling all the Markdown files into a single *compound* Markdown file
This step it is an important because it generates a single Markdown file out of all the individual Markdown source files. If you are only working with only one Markdown source file you can skip this section. 

Resources:
* TOC.md - a file where you decide upon the **order** and **hierarchy** of the *compound* Markdown file, and ultimately the EPUB 
* expand_toc.py, chapter.sh - these two scripts are used in conjunction to create the *compound* Markdown file, following the **order** and **hierarchy** of the TOC, even if the hierarchy is different inside the individual Markdown source files. Use: `python scripts/expand_toc.py TOC.md --section-pages --filter scripts/chapter.sh` 

