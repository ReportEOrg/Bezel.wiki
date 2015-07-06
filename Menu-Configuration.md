As dynamically loading content into div may result in some form of client browser memory leak (e.g. javascript global variable and function defined in the content page still reside after replaced by another content page), 

a **hybrid** approach is used where 

1. features within same "group" will use single page implementation (only content page is replaced), 

2. navigate to different feature "group" will lead to full page reload (clean up residual variable or function occupying the browser memory)

The menu configuration is kept in single JSON format file, and the buildMenu() function will construct the menu item(s) accordingly.

 