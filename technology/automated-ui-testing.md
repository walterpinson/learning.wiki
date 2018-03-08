# Automated UI testing

## Overview
Automated tests are done by [Protractor](https://www.protractortest.org) and [Appium](http://appium.io/) frameworks  
For easier dom querying most of the html elements on page are tagged with `pf-atid` attribute with help of [pf-atid](#pfatid) angular directive.

## <a name="pfatid"></a>Automation Id Directive

This directive is used to define the automation id which is then set as an attribute on tagged html element. Directive selector is `[pf-atid]`. Because its code is executed every time that angular redraws the page it is written so it will only process tagged elements when `sessionStorage` has `automation` item.  This item will be set when url has hash automation in it e.g. http://lmswww/catalog#automation.  

Simplest way to use this directive is to pass a string as automation id which will be set as `pf-atid` attribute.
<table>
<thead>
<tbody>
<tr><td>

```html
Source
<span [pf-atid]="'span1'">
</span>
```
</td><td>


```html
Result
<span pf-atid="span1">
</span>
```
</td></tr>
</tbody>
</table>
Note that inside double quotes we are dealing with angular context so here we must define id as a string inside single quotes, also we can do some concatenation, access variables defined in template or use properties from angular component.

Beside string this directive also accepts configuration object to specify that automation id should be prepended with ids/automation ids of its parents.
```json
{
    "id": "{string}", 
    "trackToParent": "{string | boolean}"
}
```
`id` - automation id we want for this element.  
`trackToParent` - when set, directive will prepend combined ids/automation ids from parent elements. Number of parents included in this prepended string is based on value provided for this property. When `trackToParent` is valid id then directive will collect ids up to its value. If provided value is not found or its value is `true` then directive will collect ids up to the html document root.  

<table>
<thead>
<tbody>
<tr><td>

```html
Source
<span [pf-atid]="'span1'">
    <span id="span2">
        <span [pf-atid]="{id:'span3',trackToParent:true}">
            <span [pf-atid]="{id:'span4',trackToParent:'span2'}">
            </span>
        </span>
    </span>
</span>
```
</td><td>


```html
Result
<span pf-atid="span1">
    <span id="span2">
        <span pf-atid="span1/span2/span3">
            <span pf-atid="span2/span3/span4">
            </span>
        </span>
    </span>
</span>
```
</td></tr>
</tbody>
</table>


To help writing e2e tests there are few options to help discover elements with automation id and generate e2e code snippets.  
These options are activated by adding **#showatids** hash to url. After page is reloaded badges will be displayed before tagged elements and if the element title is not bounded with angular then hovering over it will show automation id for it.  

![alt](../images/lms.technology.automation.atiddirective.badge.png)   

There are three actions that can be executed by clicking on badge (or element) deppending on keybord combination.
|Keybord key(s) + click|Result|
|---|---|
`ctrl`|Prints snippet for that element in console like:<br> `return element(by.css('[pf-atid="courseCatalogTable/row-0/nameCell"]');`|
`ctrl + shift` |After every click snippet is added to list and list is printed in console like: <br>`Collected snippets`<br>`return element(by.css('[pf-atid="nameHeaderTitle"]');`<br>`return element(by.css('[pf-atid="codeHeaderTitle"]');`|
|`ctrl + alt`|Shows confirmation dialog to delete collected snippets.<br>Collected snippets are cleared and new collection can be started.|