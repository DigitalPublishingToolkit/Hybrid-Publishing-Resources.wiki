The conversion form a manuscript to EPUB it is a step by step process, that consists of:

1. editing the manuscript according to the INC style guide
2. converting the manuscript files to Markdown files.
3. compiling all the Markdown files into a single *compound* Markdown file
4. ..
5. ..

**All steps (except 1) should be able to be accomplished through the makefile!**


## 3. Compiling all the Markdown files into a single *compound* Markdown file
This step it is an important because it generates a single Markdown file out of all the individual Markdown source files. If you are only working with only one Markdown source file you can skip this section. 

**Resources:**
* TOC.md - a file where you decide upon the **order**, **hierarchy** and **title names** of the *compound* Markdown file, and ultimately the EPUB 
* expand_toc.py, chapter.sh - these two scripts are used in conjunction to create the *compound* Markdown file, following the **order** and **hierarchy** of the TOC, even if the hierarchy is different inside the individual Markdown source files. 
* article.body.template.md, article.head.template.md - Pandoc templates essential to the creation of the *compound* Markdown file

**Inputs:** all markdown files under docs/ + images

**Outputs:** compound_book.md



# Folder structure
## Images
Images stored in the images/ folder, so they can be loaded in the compound_book.md and the EPUB

If you also want the images to rendered in the individual Markdown files a copy same folder, has to exist inside docs/: `docs/images`


   