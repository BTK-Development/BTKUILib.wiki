This act as category with header and row within Cohtml

### AddButton(buttonText, buttonIcon, buttonTooltip)

Creates a simple button

| Name | Description |
| ---- | ----------- |
| buttonText | *System.String*<br>Text to be displayed on the button |
| buttonIcon | *System.String*<br>Icon for the button |
| buttonTooltip | *System.String*<br>Tooltip to be displayed when hovering on the button |

#### Returns



### AddPage(pageName, pageIcon, pageTooltip, modName)

Create a new subpage as well as the button required to open it

| Name | Description |
| ---- | ----------- |
| pageName | *System.String*<br>Name of the new page, this will appear at the top of the page |
| pageIcon | *System.String*<br>Icon to be used on the button |
| pageTooltip | *System.String*<br>Tooltip to be displayed when hovering on the button |
| modName | *System.String*<br>Mod name, this should be the same as your root page |

#### Returns

Newly created page object

### AddToggle(toggleText, toggleTooltip, state)

Simple toggle element

| Name | Description |
| ---- | ----------- |
| toggleText | *System.String*<br>Text to be displayed on toggle |
| toggleTooltip | *System.String*<br>Tooltip to be displayed when hovering on the toggle |
| state | *System.Boolean*<br>Initial state of the toggle |

#### Returns

Newly created toggle object

### CategoryName

Category name, will update on the fly

### Delete


## Button

Basic button element

### ButtonIcon

Get or set the button icon, will update on the fly

### ButtonText

Get or set the text displayed on this button, will update on the fly

### ButtonTooltip

Get or set the tooltip displayed on this button, will update on the fly

### Delete

### OnPress

Action to listen for clicks of the button