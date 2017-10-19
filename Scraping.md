### About Scraping / How to Scrape
* [How to Use Chrome Scraper](https://www.promptcloud.com/blog/how-to-scrape-data-with-web-scraper-chrome)
* [How to Scrape a Site (Webscraper)](http://webscraper.io/documentation#scraping-a-site)
* [Visual scraping using browser extensions](https://data-lessons.github.io/library-webscraping/03-visual-scraping/)
* [Dealing w/ Selectors](https://github.com/martinsbalodis/web-scraper-chrome-extension/tree/master/docs)

## Guide

**HOW TO OPEN WEBSCRAPER**

1. Click the three dots button on top right of Chrome browser.
2. Go to "More Tools"
3. Click "Developer Tools" 
_Shortcut: **command + option + I**_

**CREATE A SITEMAP**
1. Click the three dots on the top right of the Webscraper window 
2. On the "Dock side" menu, select "Dock to bottom" 
3. Click "Web Scraper" 
4. Select "Create new sitemap"
5. Name your sitemap and give the start URL -> you'll get a selector called _**_root**_ (represents your starting URL)

**UNDERSTANDING SELECTORS**
* the _root is the parent of the selectors
* selectors form a tree structure: i.e. you have your _root, which is the parent of _Selector1, which is a link from that starting article or page -> for each _Selector1, a set of _Selector2 which are extracted elements from the _Selector1 link 