This page describes the features the Monaco Editor has to help make the editor accessible to all users.

> This page documents the default Monaco Editor settings and behaviour. Various editor integrators might choose to change or tweak certain editor behaviours, in which case it is best to consult their documentation.

## Keyboard Navigation

The Monaco Editor will provide an exhaustive list of commands in the **Command Palette** (<kbd>F1</kbd> or <kbd>Alt</kbd>+<kbd>F1</kbd> on Internet Explorer), so you can use the editor without using the mouse. The **Command Palette** can also be invoked from the editor's context menu.

## High Contrast Theme

The command **Toggle High Contrast Theme** in the **Command Palette** will toggle the use of the high contrast theme for the editor.

## Tab Trapping

By default, pressing <kbd>Tab</kbd> in an editable editor inserts the Tab character (or spaces depending on the Indentation setting) and does not navigate to the next focusable element. You can toggle the trapping of <kbd>Tab</kbd> with <kbd>Ctrl</kbd>+<kbd>M</kbd> on Windows and Linux and with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> on OSX and subsequent <kbd>Tab</kbd> keys will move focus out of the editor.

You can also toggle <kbd>Tab</kbd> trapping from the **Command Palette** with the **Toggle Tab Key Moves Focus** action.

## Screen Readers

The Monaco Editor supports screen readers in the editor using a strategy based on paging the text.

> When using NVDA on Windows, we recommend to install [this plugin](https://files.derekriemer.com/globalEditorTimer-1.0.nvda-addon) from [Derek Riemer](https://github.com/derekriemer), which increases NVDA's timeout for receiving a caret move event from 30ms to 200ms. This plugin will no longer be needed when NVDA ships a new version [where the built-in timeout is increased from 30ms to 100ms](https://github.com/nvaccess/nvda/pull/7201).

The **Go to Next/Previous Error or Warning** actions (<kbd>F8</kbd> and <kbd>Shift</kbd>+<kbd>F8</kbd>) allow screen readers to announce the error or warning messages.

When the suggestions pop up, they will get announced to screen readers. It is possible to navigate the suggestions using <kbd>Ctrl</kbd>+<kbd>Up</kbd> and <kbd>Ctrl</kbd>+<kbd>Down</kbd>, you can dismiss the suggestions with <kbd>Shift</kbd>+<kbd>Escape</kbd>. These alternative keybindings allow various Screen Reader software to remain in focus mode. If a suggestion has additional details, this will be read out and it is possible to read the additional details by pressing <kbd>Ctrl</kbd>+<kbd>Space</kbd>.

## Accessibility Help

You can press [TODO] to trigger the **Show Accessibility Help** dialog while in an editor to check the state of various accessibility options.