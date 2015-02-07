The conversion form a manuscript to EPUB it is a step by step process, that consists of:

1. **Manuscript: .docx** - editing the manuscript according to the INC style guide
2. **Source** - converting the manuscript files to Markdown files.
3. **Compound Source** - compiling all the Markdown files into a single *compound_book.md* Markdown file
4. **Output**
4.1 **EPUB Output** converting the compound Markdown source file to an EPUB
4.2 **ICML Output** converting the individual Markdown source into ICML files that can be imported into inDesign

**All steps can be able to be accomplished by running the makefile**

## 1.  **Manuscript: .docx** 
This is a preparatory stage. Yet it is highly important for the series of conversions that will lead to the different publication's outputs.

You'll be editing the text document handed by the author - the manuscript -,  according to a  [[style guide]]. The style guide stipulates how a text should be formatted, of which the essential rules are: 
* file saved in .docx format (an XML based format)
* titles, sections, subsections are formatted through styles.
* 



## 2. converting the manuscript files to Markdown files

pandoc -f docx -t markdown --atx-headers --extract-media=media  --template essay.md.template $in -o $out

* `--extract-media=FOLDER` -  extracts the media from source input to a specific folder. On the output files, these media (images) are given the correct reference to their new location.

## 3. Compiling all the Markdown files into a single *compound_book.md* Markdown file
This step it is an important because it generates a single Markdown file out of all the individual Markdown source files. If you are only working with only one Markdown source file you can skip this section. 

**Make:** `make compound_book.md`

**Resources:**
* compound/TOC.md - a file where you decide upon the **order**, **hierarchy** and **title names** of the *compound* Markdown file, and ultimately the EPUB. **MUST BE EDITED**
 * scripts/expand_toc.py, chapter.sh - these two scripts are used in conjunction to create the *compound* Markdown file, following the **order** and **hierarchy** of the TOC, even if the hierarchy is different inside the individual Markdown source files. 
* scripts/article.body.template.md and scripts/article.head.template.md - Pandoc templates essential to the creation of the *compound* Markdown file

**Inputs:** all markdown files under docs/ +  images/

**Output:** compound_book.md



## converting the *compound_book.md* to an EPUB

**Make:** `make book.epub`

**Resources:**
* compound_book.md 
* epub/metadata.xml -  metadata for epub  **MUST BE EDITED**
* epub/styles.epub.css  **MUST BE EDITED**
* epub/cover.png  **MUST BE CHANGED**

**Inputs:** compound_book.md

**Output:** book.epub



# Folder structure
<pre>
├── compound
│   ├── article.body.template.md
│   ├── article.head.template.md
│   └── TOC.md
├── docs
│   ├── 01_01_Introduction.md
│   ├── 01_02_Colophone.md
│   ├── 01_Intro.md
│   ├── 02_01_article.md
│   ├── 02_02_article.md
│   ├── 02_Content.md
│   └── images
├── epub
│   ├── cover.png
│   ├── metadata.xml
│   └── styles.epub.css
├── gitignore
├── guides
│   ├── Styleguide_INC_2014.md
│   └── Template_INC_essay.md
├── images
│   └── chucky.jpg
├── lib
│   └── UbuntuMono-B.ttf
├── makefile
├── README.md
├── scripts
│   ├── chapter.sh
│   └── expand_toc.py
</pre>

## compound
Resources for creating compound_book.md

## epub
Resources for creating book.epub
## Images
Images stored in the images/ folder, so they can be loaded in the compound_book.md and the EPUB

If you also want the images to rendered in the individual Markdown files a copy same folder, has to exist inside docs/: `docs/images`





   