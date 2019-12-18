# Introduction

## What is Readux?

Developed by Emory University&#39;s Center for Digital Scholarship, Readux is a new platform for reading and annotating digitized texts. A research, teaching, and publishing tool, Readux foregrounds the visual appearance of digitized works, retaining each page&#39;s original format, design, and typography. Readux pairs the book&#39;s appearance with its textual content, drawing on optical character recognition (OCR) to transparently overlay a page&#39;s text on its image. Readux offers a rich browsing interface for these digitized works, permits multimedia annotation of text and image, and supports export of interactive digital editions pairing a digitized work&#39;s pages with a user&#39;s annotations. Readux draws on the international image interoperability framework (IIIF) to support the organization of collections of digitized works hosted by diverse institutions in a single, unified point of access. Through these features Readux supports an unprecedented level of engagement with the visual and textual content of digitized texts.

## Who should use Readux?

- People who like books: For anyone interested in browsing, researching, teaching, and publishing with digitized books, Readux offers an interface that enables deep and wide ranging forms of engagement. Readux&#39;s browsing interface makes paging through or searching digitized books easy. The platform&#39;s annotation tool enables researchers to take notes on books of interest. Teachers can also invite students to annotate works in Readux and export their additions to share with instructors. Anyone can use Readux&#39;s export feature to publish a version of a book to the web featuring their annotations.
- Collection stewards, scholars, and archivists: Librarians and archivists responsible for stewarding texts with visual interest or scholars of such materials can use Readux to organize and share collections of digitized works. Collection stewards can use Readux to encourage public and scholarly engagement with marquee collections of printed works and can collaborate to create collections of related works from multiple institutions. Scholars can use Readux to organize, teach with, and encourage further research with thematic collections of materials at their home institution and/or artchives around the world.
- Libraries, archives, and publishers: Libraries and archives establish a Readux site as a platform to facilitate engagement with their digitized works, organizing collections representing key archival strengths, faculty members&#39; research and teaching interests, or any other organizational scheme. Pubishers can use Readux to host digital scholarly editions and thematic research collections. Working with sys admins, editors and archivists at such institutions can leverage Readux&#39;s unique functionality to enable deep engagement with scholarly editions and thematic research collections.

# Collections and Volumes

Readux offers users two ways to browse digitized works: collections, and volumes.

## What are Collections?

- Collections in Readux are selections of digitized books organized around a theme by site administrators. Readux sites can include many, few, or even no collections, and volumes can feature in more than one collection.
- From the home page of a Readux site, users can access collections in two ways.
  - By clicking on a &quot;featured collection&quot;—a collection the site&#39;s administrators have chosen to emphasize—at the top of the site&#39;s right-hand column.
  - By clicking on the &quot;Collections&quot; link in the site&#39;s navigation menu at the top of the page.
- The &quot;Collections&quot; page
  - Clicking on the collections link takes users to a page featuring all of the site&#39;s collections. Each collection has a title and an image representative of its contents.
  - The page also details how many volumes are in each collection.
  - Click on the entry for a collection to visit the landing page for that collection and browse the volumes it contains.
- Browsing Collections
  - Clicking on a featured collection on the home page, or a collection on the collections page takes a user to the landing page for that collection, where a user can learn more about the collection and browse its contents.
  - Each collection page includes general information about the collection including a title, image, and short description describing the collection.
  - Each collection page also includes information about each volume the collection contains: an image, the title of the volume, and publication information such as the author, publication date, publisher, and city, and when the volume was added to Readux.
  - Users can sort the list of the volumes by their titles, author, date published, or date added to Readux by clicking on the term to the right of the &quot;Sort by:&quot; text above the list of volumes. Clicking on the upward or downward facing arrows at the top right of the list of volumes orders the list in ascending or descending order.

## What are Volumes?

- Volumes in Readux represent individual digitized works. A Readux site can include any number of volumes from one or more archives. Volumes can be included in one or more collections, or no collection at all.
- There are multiple ways to access volumes.
  - From the home page of Readux users can click on a featured volume in the right column beneath featured collections.
  - From the home page users can also click on the &quot;Volumes&quot; link in thenavigation menu at the top of the page.
  - Users can also access volumes by clicking on the entry for a volume in the list on a collection landing page in which the volume is included.
- Browsing volumes
  - Clicking on a volume brings up a landing page for the volume that provides information about the digitized work it represents and enables browsing and annotation.
  - Breadcrumbs at the top of the page offer links to the home page and, if the volume was accessed through a collection, the collections page and landing page for the collection in which the volume was accessed.
  - The volume&#39;s title appears beneath this and, under it, an interface for browsing the volume&#39;s pages.
  - To the right of the browsing interface is basic information about the volumes, links to take actions relating the volumes, and URLs for files and permanent links related to the volume.

## What Is IIIF? What Are IIIF Manifests?

[JOANNA]

# Annotation

To annotate volumes in Readux, you need to be logged in. Otherwise, you will only have access to the pointer tooltip in the upper left corner of the viewer:

[image for tool tip without login]

Once logged in, users can see the full range of annotation tooltips:

[image for all tool tips]

To perform an annotation, select the appropriate tooltip and then click and drag on the image to select either a region of the page or the text. Readux offers a range of tooltips for annotating a page region: rectangle, circle, freeform, polygon and point selectors. At the time of this writing, there is bug that causes all shape selectors to save as rectangles some of the time but this should be resolved in a future release.

Selecting text requires use of the OCR (optical character recognition) tooltip: [image for OCR tooltip] After clicking on the tooltip, you can click and drag across the text to access the text data as it is overlaid on top of the page image. If you decide to cancel a selection, you may notice the text is still selected and you may be unable to select new text. To resolve this, simply click anywhere outside the viewer, re-select the OCR tooltip and begin annotating once more.

Once a page region or text portion is selected, an annotation window will appear. The annotation window supports rich text formatting as well as multimedia annotations.

[image for annotation window]

You can embed an image or a video by clicking on the appropriate icon in the annotation window and supply a link to where the image or video is served from. Readux does not enable upload of images so you will need ensure your content is hosted somewhere that can be accessed via link.

A future release of Readux will enable the use of tags attached to annotations.

Another future feature of Readux is the ability to add embed links to related pages in a volume to an annotation. A user will be able to perform a full-text search on the volume and select a relevant page to link to. The annotation will then contain a shortened link to that page.

# Export

Readux is designed to make it easy to take your annotations with you. After making annotations, you will need to refresh your browser before you can export. Following a refresh, click on the &quot;Export annotations&quot; button in the left side panel under &quot;Actions.&quot;

Readux offers three forms of export:

- IIIF bundle for preservation
- Jekyll bundle for personal hosting
- GitHub reposistory with a Jekyll site

## IIIF Bundle

The IIIF bundle is zip file containing the a series of data files that represent the volume. It includes a IIIF manifest for the digitized book and an annotation list for each page that includes both the encoded text of the book and annotations created by the user who created this export. This bundle can be used to archive the recognized text and annotations for preservation and future access.

## Jekyll Bundle

The Jekyll bundle for personal hosting is a zip file containing a complete website for the volume that is powered by the Jekyll web framework. [Jekyll](https://jekyllrb.com/) is a static site generator that uses the Ruby programming language to produce web pages with fixed content. The bundle is designed for deployment to a server of your choice but you can easily host it for free on GitHub by selecting the third option &quot;Publish Jekyll site on GitHub.&quot;

## GitHub Repository

Publishing directly to Github requires that you are logged in using a GitHub account. A future release of Readux will enable users to link their GitHub accounts to other social media logins but as of now, you must use GitHub to sign in if you want to export an annotated edition directly to GitHub.

After the export processes completes, a page will appear with two links. The first is the to the GitHub repository where all the code is stored. The second is link to your newly generated website.

[image for links after export]

Exported volumes are complete websites all of the volume&#39;s pages and annotations. They use a left-side drawer for navigation:

[image of readux exported site]

To export a volume to GitHub, you simply need to provide a name for the code [repository](https://help.github.com/en/github/getting-started-with-github/github-glossary#repository). This name should be unique among the repositories under your account, otherwise you will encounter an error when trying to export. You can find a list under the &quot;Repositories&quot; tab on your Github profile page:

[image for github repos]

You can easily [edit the content](https://help.github.com/en/github/managing-files-in-a-repository/editing-files-in-your-repository) of your exported site and after a brief period of time (typically 1-5 minutes), you will see the updated changes on your published site.