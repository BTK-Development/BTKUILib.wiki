This object represents a page that exists in Cohtml

### Constructor(modName, pageName, rootPage, tabIcon, category)

Create a new page object, this will automatically be created within Cohtml when it is ready

| Name | Description |
| ---- | ----------- |
| modName | *System.String*<br>Name of your mod, you can use this to have multiple mods use the same root tab |
| pageName | *System.String*<br>Name of the page, this isn't visible anywhere |
| rootPage | *System.Boolean*<br>Sets if this page should also generate a tab |
| tabIcon | *System.String*<br>Icon to be displayed on the tab |
| category | *BTKUILib.UIObjects.Category*<br>Only set if this page was created from a category |

### Constructor(elementID)

Internal use only, maps this page element to an existing element in the menu

| Name | Description |
| ---- | ----------- |
| elementID | *System.String*<br>ElementID matching the existing element |

### AddCategory(categoryName, modName)

Add a new category to this page, for use on Protected pages only

| Name | Description |
| ---- | ----------- |
| categoryName | *System.String*<br>Name of the category, displayed at the top |
| modName | *System.String*<br>Name of the mod creating the category, should match other usages |

#### Returns

A newly created category

### AddCategory(categoryName)

Add a new category (row) to this page

| Name | Description |
| ---- | ----------- |
| categoryName | *System.String*<br>Name of the category, displayed at the top |

#### Returns

A newly created category

### AddSlider(sliderName, sliderTooltip, initialValue, minValue, maxValue, decimalPlaces)

Create a slider on the page

| Name | Description |
| ---- | ----------- |
| sliderName | *System.String*<br>Name of the slider, displayed above the slider |
| sliderTooltip | *System.String*<br>Tooltip displayed when hovering on the slider |
| initialValue | *System.Single*<br>Initial value of the slider |
| minValue | *System.Single*<br>Minimum value that the slider can slide to |
| maxValue | *System.Single*<br>Maximum value the slider can slide to |
| decimalPlaces | *System.Int32*<br>Set the number of decimal places displayed on the slider |

#### Returns



### AddSlider(sliderName, sliderTooltip, initialValue, minValue, maxValue)

Create a slider on the page

| Name | Description |
| ---- | ----------- |
| sliderName | *System.String*<br>Name of the slider, displayed above the slider |
| sliderTooltip | *System.String*<br>Tooltip displayed when hovering on the slider |
| initialValue | *System.Single*<br>Initial value of the slider |
| minValue | *System.Single*<br>Minimum value that the slider can slide to |
| maxValue | *System.Single*<br>Maximum value the slider can slide to |

#### Returns



### Delete

### MenuSubtitle

Get or set the menu subtitle displayed at the very top of the QM, will update on the fly

### MenuTitle

Get or set the menu title displayed at the very top of the QM, will update on the fly

### OpenPage

Opens this page in Cohtml