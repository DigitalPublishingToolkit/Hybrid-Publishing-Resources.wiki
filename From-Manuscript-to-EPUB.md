The conversion form a manuscript to EPUB it is a step by step process, that consists of:

1. **Manuscript** - .docx - editing the manuscript according to the INC style guide
2. **Source** - converting the manuscript files to Markdown files.
3. **Compound Source** - compiling all the Markdown files into a single *book.md* Markdown file
4. **Outputs**
4.1 **EPUB Output** converting the compound Markdown source file to an EPUB
4.2 **ICML Output** converting the individual Markdown source into ICML files that can be imported into inDesign

**All steps can be able to be accomplished by running the makefile**

## 0. Work Environment
* shell
* working directory - folder structure
* git


## 1.  Manuscript: .docx 
This is a preparatory stage. Yet it is highly important for the series of conversions that will lead to the different publication's outputs.

You'll be editing the text document handed by the author - the manuscript -,  according to [[INC styleguide]]: section "Document Formatting/Layout", subsection "General". 

Do pay special attention to this part of the  [[INC styleguide]]. Following it rigorously will ensure that your manuscripts will convert flawlessly to markdown (the next step).  


**Masterclass:** Add correct headings to file `docx/1_1-Hart_Keith.docx` 


## 2. Source: converting the manuscript files to Markdown files
 Run: `make markdowns`  to start this stage. 

This command will **convert all the `.docx` files inside the `docx/ `folder into corresponding markdown files inside `md/ folder`**. 

The resulting **markdown files are meant as  source  files**, from which all of the publication's outputs will be generated. 

The reason for using markdown as a the *source format* comes from easiness by which they can be read and written, they high compatibility with other markup languages (HTML, ICML) and the corresponding outputs (EPUB/Website, inDesign Project)
 
### 2.1 Images in Markdown
At this stage you should insert the images in to the essay, now in markdown format.

First of all, you need to **save all the images included in the essays in the folder**
 `md/imgs/` 
Then **place the images on the markdown files**:
`![My image caption](imgs/myImage.jpg)`

Don't forget to **include captions**, if the image has them. Markdown captions will become visible, and associated to the image in the EPUB output

### 2.2 Metadata in Markdown
Each of the resulting markdown files contain  a **metadata header**. You can fill those fields with the corresponding information.

Note on metadata: You can change the metadata fields and values that are added to each article, by editing the template file used to generate the markdown files: `essay.md.template` 


**Masterclass:** In `md/1_1-Hart_Keith.md` complete the metadata, and insert images in their correct location.  



## 3. Assembling the Markdown source files into book.md
 Run: `make book.md`  to start this stage. 

The command will generate a single Markdown file `book.md` and save it it inside the `md/` folder 

`book.md` is comprised of the content from all the individual Markdown source files inside the `md/` folder, in alphabetical order (00 to ZZ).

The `book.md` file will, in step 4.1 give origin to the EPUB output.


# 4. **Outputs**
## 4.1 **EPUB Output** converting the compound Markdown source file to the EPUB  `book.epub`

 Run: `make book.epub`  to start this stage. 

### Essential files:
This step requires a few resources, that will be fed into the production of the EPUB, such as its cover image, metadata, stylesheet, and fonts.
 
This files will strongly influence the EPUB's outcome, and consequently should be edited and customized for each publication or series of publication 

* epub/metadata.xml -  metadata for epub
* epub/styles.epub.css  **MUST BE EDITED**
* epub/cover.png  **MUST BE CHANGED**

### Optional fonts:
* lib/ - folder for storing custom fonts, that will be used in the EPUB

**Note on the use of custom fonts**: If you choose to use fonts, make sure to change the makefile to include the use of fonts in the makefile epub rule, such as in the rule bellow, where ` --epub-embed-font=lib/UbuntuMono-B.ttf \ ` was added to allow for the use of the Ubuntu Mono font.

book.epub: book.md epub/metadata.xml epub/styles.epub.css epub/cover.png
        pandoc \
                --from markdown \
                --to epub3 \
                --self-contained \
                --epub-chapter-level=2 \
                --epub-stylesheet=epub/styles.epub.css \
                --epub-cover-image=epub/cover.png \
                --epub-metadata=epub/metadata.xml \
                --epub-embed-font=lib/UbuntuMono-B.ttf \  
                --default-image-extension png \
                --toc-depth=2 \
                -o book.epub \
                book.md



## 4.2 ICML files for inDesign 
 Run: `make icmls`  to start this stage. 

The individual Markdown source files, stored in `md/`, can be converted into ICML files that can be imported into inDesign. 

ICML files are useful, since they ensure that the structural information of the Markdown source files is also present in an inDesign projects.

Another point in favor of ICML is the possibility of updating the content and structure of the inDesign projects, by updating the Markdown source files, converting the once more to ICML. For this to happens is however necessary that inDesign remains linked to its source, and that the designers works with paragraph and chapter styles, instead of directly into the text.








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





   