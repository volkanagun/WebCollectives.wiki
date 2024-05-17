# Introduction to Folder Hierarchy

The source code and resource folder is separated. Resource folder contains the htmls folder and txt folder.

![](https://github.com/volkanagun/WebCollectives/blob/master/resources.png) 

Source folder contains utils, and crawler packages. Other source packages are not required but are used to compare the software with other approaches.     

![](https://github.com/volkanagun/WebCollectives/blob/master/source.png) 

# Quick Introduction to Code

The classes of WebCollectives can be grouped into three based on their functionality. WebFlow is the main container class used to define navigation between pages and contains the WebTemplate class which is responsible from downloading and extracting links and content. WebTemplate class contains LookupPattern an tree structure imperatively defines the extraction rules of the relevant contents. Since HTML or XML structures are formed as a tree, the LookupPattern can be defined in the same manner to match as template.

The flow of defining  a crawler and extractor, the domain must be analyzed by inspection mode of a Web browser. After the rules are found from the domain a LookupPattern can be defined.

```Java
//Contructor: Type of pattern,  XML tag in the result, start regex, end regex           
LookupPattern linkPattern = new LookupPattern(LookupOptions.URL, LookupOptions.MAINPAGE, 
  "<div class=\"row\">", "</div>")
 //same marker of start and end regex definitions
 .setStartEndMarker("<div", "</div>")
 //Sub pattern linkPattern must contain this subpattern
 .addPattern(new LookupPattern(LookupOptions.URL, LookupOptions.ARTICLELINK, "<a href=\"", "\""));

```  
   
The LookupPattern is used to match the text between the end of start and the start of the end regex pattern. In the above example the content of the following HTML patterns will be captured. In this case these are `www.google.com/hello_world` and `github.com/hello_world`. 

 ```
<div class="row">  
<a href="www.google.com/hello_world"/>
</div>

<div class="row">  
<a href="github.com/hello_world"/>
</div>
```

In order to use this LookupPattern a WebTemplate class must be defined. The WebTemplate class uses url seeds to generate and crawler the data and it uses the LooupPattern object to extract the content.

```Java
WebTemplate linkTemplate = new WebTemplate(LookupOptions.ARTICLEDIRECTORY, "article-links", domain)
                .addSeed("news", "https://haberglobal.com.tr/gundem")
                .addSeed("news", "https://haberglobal.com.tr/dunya")
                .setLinkPattern("(.*?)\\d+",null)
                .setDoFast(false)
                .setDoDeleteStart(true)
                .setSleepTime(1000L)
                .setThreadSize(1)
                .setDomain(domain)
                .setNextPageSuffix("/")
                .setNextPageStart(1)
                .setNextPageSize(2)
                .setMainPattern(linkPattern);
``` 

The linkTempalte object will  download and extract the content. Also it will save them into the path defined by LookupOptions.ArticleDirectory, and it will name the files with a starting `article-links`. It will use only the domain urls. So domain can be defined here as `haberglobal.com.tr`. The content must match the `(.*?)\\d+` regex pattern. This indicates that any thing which ends with a number is accepted as the content. The seeds will be generated between 1 and 2 pages. In the above example the following links will be generated and downloaded for extraction.

* https://haberglobal.com.tr/gundem/1/
* https://haberglobal.com.tr/gundem/2/
* https://haberglobal.com.tr/dunya/1/
* https://haberglobal.com.tr/dunya/2/
 
Note that the string after the page number must be set to use the generation. Here it is set to `/` by .setNextPageSuffix("/")   

The link extraction can be combined end to end to another extraction template. In order to define the connection a WebFlow must be used. Here the code block given below is an example for crawling and extracting the content of the links.

```java
LookupPattern articleLookup = new LookupPattern(LookupOptions.ARTICLE, LookupOptions.ARTICLETEXT, 
                 "<div class=\"content-text\"(.*?)>", "</div>")
                 .setStartEndMarker("<div", "</div>")
                 //extract the first appearance (nth) of this pattern
                 .setNth(0)
                 .addPattern(new LookupPattern(LookupOptions.ARTICLE, LookupOptions.ARTICLEPARAGRAPH, 
                 "<(p|h2(.*?))>", "</(p|h2)>")));


WebTemplate articleTemplate = new WebTemplate(LookupOptions.ARTICLEDIRECTORY, "article-text", domain)
                .setType(LookupOptions.ARTICLEDOC)
                .setMainContent(true)
                 //Lookup every pattern if a subpattern is missing do not save the extraction
                .setLookComplete(true)
                 //If set to true, will delete old content in this directory.
                .setDoDeleteStart(false)
                .setThreadSize(1)
                .setDoFast(false)
                .setSleepTime(1000L)
                .setDomain(domain)
                 //save HTML content also to path defined by LookupOptions.HTMLDIRECTORY
                .setHtmlSaveFolder(LookupOptions.HTMLDIRECTORY)
                .setMainPattern(articleLookup)
                .setForceWrite(true);

        //connect links to article content extraction
        linkTemplate.addNext(articleTemplate, LookupOptions.ARTICLELINK);
        //use linkTemplate as the entry point
        WebFlow flow = new WebFlow(linkTemplate);
```