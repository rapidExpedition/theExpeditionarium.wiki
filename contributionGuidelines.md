As this work will remain open-source, its development will be public, and its contents available for copy and alteration.  It is open to contribution and always in need of interested and highly motivated collaborators.

## How to Contribute

The simplest means of contribution would be to correct errors or make suggestions on existing material by following the edit icons found in the top-left corner of each page.  These will either bring you to a page's source or more likely to whatever [wiki-based content](https://help.github.com/articles/about-github-wikis/) might be [transcluded](#wiki-transclusion) there.  In the case of the former, one will encounter [front matter](https://jekyllrb.com/docs/frontmatter/) and possibly some [Liquid templating](https://jekyllrb.com/docs/templates/) along with text written in [Markdown syntax](http://commonmark.org/), but in the case of the latter, one should only find the text.

In many cases with the wiki material, one may notice indication of that text being a work in progress.  This material is likely in need of assistance or suggestions, but it is important to keep in mind that such material is likely in active development and with some idea of its trajectory already in the mind of its author, who may or may not heed suggestions (but don't let that deter you).

Non-wiki material has the option of either being edited directly on [GitHub](https://github.com) or with [Prose.io](http://prose.io/); but unfortunately Prose.io does not recognize GitHub wiki content, and so that content can only be edited directly on GitHub if relying on the site as one's contribution portal.

Incidentally, such reliance is by no means the recommended way of interacting with this content.  The following elaborates the alternative and recommended approach.

### A word on git

This work relies on [git](http://git-scm.com/) versioning, distribution, and collaboration.  It is recommendable that one [try git](http://try.github.com/) before diving into contributing in this fashion.  While this might seem daunting at first, it is worth noting that interacting with git locally (rather than relying on GitHub's own interface) has the benefit of greater portability, allowing one to work from within any preferred text editing environment.  After all, authorship is like any other craft and benefits from use of [appropriate tools](https://github.com/karthik/markdown_science/wiki/Tools-to-support-your-markdown-authoring). <!--#TODO: devise some resource in [rapidExpedition.pub](https://www.rapidexpedition.org/rapidexpedition/pub) which draws off of https://github.com/karthik/markdown_science/wiki/Tools-to-support-your-markdown-authoring but possibly more opinionated
-->

#### Cloning

Contributing more directly is somewhat advanced:  It is necessary to first [fork](https://help.github.com/articles/fork-a-repo/) and then [clone](http://git-scm.com/book/en/Git-Basics-Getting-a-Git-Repository#Cloning-an-Existing-Repository) whichever repository you wish to work on in order to submit or edit articles here.  As this project makes extensive use of submodules, it is recommended that one do so in this manner:

`git clone --recursive https://github.com/rapidExpedition/rapidExpedition.git`

Alternatively one could do this:

`git clone --recursive https://github.com/YOUR_USERNAME/YOUR_FORK.git`

The former might prove the better choice, however, though it will still require some configuration of `git remote`, `.gitmodules`, and `.gitignore` (to ignore the changes to `.gitmodules`) in which the origin is changed to `upstream` and one's own fork is added as `origin`.<!-- #TODO: really need to find out if this is possible to accomplish more simply with a script and maybe offer a simple curl command, maybe even allowing the user to specify whether they want the site's battery of repos or the entire project's super repo
-->

#### A note on navigating the super-project

This project has a complex directory structure with some redundancy and many relevant submodules residing in subdirectories (`_includes` in the case of those wikis relevant to the site), and so it is important that first one thoroughly explores the site before attempting to make sense of the repository itself.  The READMEs throughout the project's directories should help to make some greater sense of that structure, however, and so it would be equally as important to traverse the repo on GitHub as well in order to take full advantage of the HTML-rendering of those READMEs.

### Wiki-Transclusion

In attempting to edit most pages on this site, one may notice some expected content missing if attempting this from a cloned directory or from the GitHub repository, rather than from the site itself which automatically redirects to the appropriate content in most cases.  In such cases where it might not, that content is likely pulled from a different source than the main body of the relevant content.  For instance, a GitHub wiki's sidebar might be pulled into a page as content (rather than as a sidebar) but not appear when editing that page's content.  This behavior is by design, and one should rest assured that if they do not know how or where to find that ancillary content, they likely have no great cause in editing that particular material.  Further guidelines on this are forthcoming as the *wikiTransclusion* project develops.<!-- #TODO: further elaboration on wikiTransclusion guidelines
-->

### Task Management

This project includes some task management written right into the comments in the form of `TODO` tasks or other task-related objects of a similar nature.  These will be dispersed throughout the documentation and source of the project and can easily be addressed as such by changing a task to `DOING` or `DONE`, depending on the status of the particular task.  Additionally, `NOTE` and `IDEA` can be used for less specific or ancillary task-related objects as well any other class of object one might deem necessary (care should be taken to choose well and only as absolutely necessary to keep such classes to a minimum).

This system derives from and works best with [imdone](https://imdone.io/) and its [Atom](https://atom.io/) [add-on](https://atom.io/packages/imdone-atom) in which each object is detected, cataloged, and represented as a hypertext formatted kanban card, facilitating more dynamic interaction with the object than possible from the raw text.  These may link or be linked to issues on GitHub, though this implementation is currently tentative in the context of this site.<!--#TODO: consider migrating imdone issues to the super-repo and simply referencing those from theExpeditionarium's own issues when appropriate
-->

### Review and Revision

This project is utilizing an experimental flow for the review and revision of all prose content.  The prescribed means for making changes to completed drafts is by use of [CriticMarkup](http://criticmarkup.com/).

Any text containing this markup should be committed to a designated [branch](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) with a [pull-request](https://help.github.com/articles/about-pull-requests/) initiated for the review of those marked up revisions.  The revisions must then be accepted and rejected and committed to the branch.  That process must be completed with all CriticMarkup cleared from the text before the pull-request can be accepted and its changes merged into the master branch (the branch from which the site is built and deployed).

Likewise should new posts to the [blog](https://www.rapidexpedition.org/blog/) be submitted, reviewed and revised in this fashion.  An example of this process can be seen [here](https://github.com/rapidExpedition/theExpeditionarium/pull/9).<!--#DOING: explain our present use of CriticMarkup, branching, and pull requests for the review and revision of prose
#IDEA: if Jekyll can be configured to ignore CriticMarkup, some markup, like comments and highlighting might be tolerable within text in the master branch
-->

## Why to Contribute

This work exists for the purpose of establishing permanent and permanently evolving guidelines for the essential tasks which befall a modern citizen of the global community.  It is for the development of proficiency in those tasks as well as to explore and discover just what sort of tasks might prove worthy of and conducive to a productive and proficient life.  In short are we after a characterization of a complete and competent stewardship of life and civilization at large.

Written language is a well-established means of conveying ideas, and when ideas are shared and shaped collectively, they affect the development and history of the world at large.  Thus, a concise and adaptive expression of ideas with substantial and universal utility could achieve a lasting and manageable legacy.


<!-- #DONE: really need this page to explain [IMDONE](https://imdone.io/) implementation as well as wiki contribution (which will be distinct from general site contribution, as I want to direct people to edit the wiki itself, rather than its subtree manifestation on the site; and I believe that's doable through the prose and octicon JS) +wikiTransclusion +feature id:4 gh:6
#TODO: explain our [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) numbering system for [reference links](http://spec.commonmark.org/0.28/#reference-link) and [footnotes](https://stackoverflow.com/a/32119820/8304877) id:14
  #NOTE: our present method for [footnotes](https://stackoverflow.com/a/32119820/8304877) is a bit clunky and should ideally be replace with [Kramdown's method](https://kramdown.gettalong.org/syntax.html#footnotes), since our website presently uses Kramdown syntax, but as that method is not compatible with GitHub-flavored markdown (CommonMark, as it so happens), we are using a more compatible HTML-oriented method, pending any changes to GitHub or the event of no longer needing GitHub id:14
#IDEA: consider using [CriticMarkup](http://criticmarkup.com/), but probably only if we can figure out how to configure Jekyll to hide that markup when it builds.  It would be useful if [Prose](http://prose.io) or Atom (Atom does have [*some*](https://atom.io/themes/pen-paper-coffee-syntax) [support](https://github.com/shd101wyy/markdown-preview-enhanced/issues/591#issuecomment-326782396)) recognized CriticMarkup, as well, but we'll just have to make do and perhaps [roll our own solution](https://www.rapidexpedition.org/waypoint/rapidex/) in regard to that id:16
  #NOTE: we could suggest that CriticMarkup be used only in pull requests and never merged into the master branch id:16
#IDEA: [BibTex](http://www.bibtex.org/Using/) support?  We'll have to use the [jekyll plugin](https://github.com/inukshuk/jekyll-scholar) and figure out a good flow for push site builds to gh-pages (which we need to do anyway) id:17
#IDEA: consider using and explaining CODEOWNERS
#IDEA: consider having all three editing icons on pages that pull from the wiki as well as from the site's source
-->
