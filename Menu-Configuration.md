As dynamically loading content into div may result in some form of client browser memory leak (e.g. javascript global variable and function defined in the content page still reside after replaced by another content page), 

a **hybrid** approach is used where 

1. features within same "group" will use single page implementation (only content page is replaced), 

2. navigate to different feature "group" will lead to full page reload (clean up residual variable or function occupying the browser memory)

The menu configuration is kept in single JSON format file, and the buildMenu() function will construct the menu item(s) accordingly.

The configuration support 2 level of tree menu items.

The top level menu item attributes
<table>
    <tr>
        <th>#</th>
        <th>Attribute Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>1</td>
        <td>id</td>
        <td>Identity of menu item</td>
    </tr>
    <tr>
        <td>2</td>
        <td>group</td>
        <td>group name of top level menu item</td>
    </tr>
    <tr>
        <td>3</td>
        <td>name</td>
        <td>Display name</td>
    </tr>
    <tr>
        <td>4</td>
        <td>iconClass</td>
        <td> <strong>OPTIONAL</strong> class name for icon</td>
    </tr>
    <tr>
        <td>5</td>
        <td>href</td>
        <td> <strong>MANDATORY ONLY if NO subitem</strong> the url to access the feature. <strong>MUST</strong> contain "template" html page with "group" and "target" query parameters</td>
    </tr>
    <tr>
        <td>6</td>
        <td>pageContent</td>
        <td><strong>MANDATORY ONLY if NO subitem</strong> the content page name to be loaded in the include div</td>
    </tr>
    <tr>
        <td>7</td>
        <td>subMenuItems</td>
        <td> <strong>OPTIONAL</strong> list of submenu item(s)</td>
    </tr>
</table>

Sub Menu Item Attributes
<table>
    <tr>
        <th>#</th>
        <th>Attribute Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>1</td>
        <td>id</td>
        <td>Identity of menu item</td>
    </tr>
    <tr>
        <td>2</td>
        <td>name</td>
        <td>Display name</td>
    </tr>
    <tr>
        <td>3</td>
        <td>href</td>
        <td> the url to access the feature. <strong>MUST</strong> contain "template" html page with "group" and "target" query parameters</td>
    </tr>
    <tr>
        <td>4</td>
        <td>pageContent</td>
        <td>the content page name to be loaded in the include div</td>
    </tr>
</table>

Sample Configuration
```
{
    "menuItems":[
        {
            "id"       : "Dashboard",
            "group"    : "Dashboard",
            "name"     : "Dashboard",
            "iconClass": "fa fa-dashboard fa-fw",
            "href"     : "../dashboard/dashboard.html?group=Dashboard&target=Dashboard",
            "pageContent" : "dashboard_content.html"
        },
        {
            "id"       : "Model",
            "group"    : "Model",
            "name"     : "Model",
            "iconClass": "fa fa-table fa-fw",
            "subMenuItems": [
                {
                    "id"  : "ManageModel",
                    "name": "Manage Model",
                    "href": "../model/model.html?group=Model&target=ManageModel",
                    "pageContent" : "model_content.html"
                },
                {
                    "id"  : "NewSimpleTableModel",
                    "name": "New Simple Table Model",
                    "href": "../model/model.html?group=Model&target=NewSimpleTableModel",
                    "pageContent" : "model_wizard_simple_table.html"
                },
                {
                    "id"  : "NewJoinedQueryModel",
                    "name": "New Joined Query Model",
                    "href": "../model/model.html?group=Model&target=NewJoinedQueryModel",
                    "pageContent" : "model_wizard_joined_query.html"
                }			`
            ]
        }
    ]
 }
```
