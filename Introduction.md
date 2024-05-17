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
LookupPattern linkPattern = new LookupPattern(LookupOptions.URL, LookupOptions.MAINPAGE, "<div class=\"row\">", "</div>")
 //same marker of start and end regex definitions
 .setStartEndMarker("<div", "</div>")
 //Sub pattern linkPattern must contains this subpattern
 .addPattern(new LookupPattern(LookupOptions.URL, LookupOptions.ARTICLELINK, "<a href=\"", "\""));

```  
   
The LookupPattern is used to match the text between the end of start and the start of the end regex pattern. In the above example the content of the following HTML patterns will be captured.

 ```
<div class="row">  
<a href="www.google.com/hello world"/>
</div>

<div class="row">  
<a href="github.com/hello world"/>
</div>
```



