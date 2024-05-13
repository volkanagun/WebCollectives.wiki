# WebCollectives : A lightweight Web Crawler and Web Content Extractor in Java

![Original Software](![Original Software](![](https://github.com/volkanagun/WebCollectives/blob/master/image.png)))

WebCollectives is a crawler and content extractor written in Java. It uses tree patterns for extraction and collecting links from seed pages. The main objective of WebCollectives is to match the template of the seed URL with predefined rule template and extract content from these pages. The flow of the download process such as collecting predefined pages, extracting target links and navigating those links and extracting relevant content can be easily defined. The main features of WebCollectives is given as follows:

* Use JavaScript calls to navigate through the pages with Selenium API.
* Use seed generation process to automatically create URLs from date, page, and dictionary patterns.  
* Use template matching capability with hierarchical rule templates.
* Use pipeline to navigate domain with extracted content such as genre contents, authors, and links.


# The Documentation

Documentations contains he following content.

1. Folder hierarchy, its content, and API introduction.
2. Creating basic content extraction example.
3. LookupPattern class and its options.
4. WebSeedGenerator class and its options.
5. WebFlow example for naviation in the Web domain.
