# Presentation

Extractify is a free extension for Chrome, developed in JavaScript under Bracket, whose purpose is to scrape structured data on the web. It is particularly designed for collecting comments or online conversations such as forums.

It allows you to:

* Select structured information on a web page (like tables with rows and columns), by direct selection on the web page, or manual selection by entering HTML tags and related CSS code
* Select the pagination of pages with the same structure and level
* Repeat the process as many times as desired for lower levels
* Scrape the whole selection
* Finally, obtain a file in json format that can be easily imported in other software, [in L@ME for example](https://github.com/fredericvergnaud/lame).

What it does not allow: everything else!

# Manual installation for Chrome

* Go to [Releases](https://github.com/fredericvergnaud/extractify/releases) to download the latest version and unzip it
* In Chrome adress bar, go to extensions page by typing chrome://extensions/ and load the folder extractify as an unpacked extension

# Usage

## 1. Introduction

From a technical point of view, Extractify uses the identification of HTML elements within the structure of a web page to extract the data. To find these HTML elements, called tags, Extractify relies on the CSS code (style sheets) that will manage their formatting (see the selection possibilities in appendices).

Conceptually, for Extractify, the level is the depth of a page. The page on which you are going to run the plugin for the first time will be level 0. The deeper pages that can be reached by hyperlinks will therefore be at levels -1, then -2, then -3 ...etc. 

On each page, Extractify considers that the data you want to extract is structured in rows and columns, i.e. in the form of a table. You will therefore first have to select rows, then columns within these rows.
Then, you can select pagination links, i. e. links to pages of equivalent depth to the observed page and structured in the same way as the observed page.

Finally, you can add a lower level by selecting links to this lower level that will be located within the lines already selected.

Extractify was initially developed to extract conversational data from online forums. 
Using such a typical example of its use, you will start by running Extractify on the page that will display all the forums to be scrapped as links. This page will be considered as level 0. 
Each link on this page, leading to each forum, will be a link to a lower level (level -1) of that forum. This lower level will display the topics. 
Then each link to each topic will itself be a link to a lower level (level -2) of that topic. This lower level will display the messages. 
Thus, scrapping a web page displaying links to forums will be like scrapping 3 levels of depth: 
1) Level 0 : the page displaying the forums, from which, in addition to the forum link, we can extract the forum title, its number of views, its number of responses...etc.
2) Level -1 : the pages displaying the topics of these forums, from which, in addition to the topic links, we will be able to extract the title of the topic, its number of views, its number of responses ...etc.
3) Level -2 : the pages displaying the messages of these topics, from which we can extract the author's name, the date of the message, the message ...etc.

## 2. Presentation of the interface



