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
 //Sub pattern linkPattern must contains this subpattern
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
