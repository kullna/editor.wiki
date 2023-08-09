# Interface: NewlineProcessorOptions

The `NewlineProcessorOptions` interface specifies the options that can be passed to the default
newline processor.

Please see [Processors](../wiki/Exports#processors) for more information.

## Table of contents

### Properties

- [indentOn](../wiki/NewlineProcessorOptions#indenton)
- [moveToNewLine](../wiki/NewlineProcessorOptions#movetonewline)
- [preserveIdent](../wiki/NewlineProcessorOptions#preserveident)
- [tab](../wiki/NewlineProcessorOptions#tab)

## Properties

### indentOn

• **indentOn**: `RegExp`

The `indentOn` option specifies a regular expression that is used to determine whether the
editor should indent the new line further when the user presses the enter key.

#### Defined in

[input_processors/newline_input_processor.ts:38](https://github.com/kullna/editor/blob/77c45ba/src/input_processors/newline_input_processor.ts#L38)

___

### moveToNewLine

• **moveToNewLine**: `RegExp`

The `moveToNewLine` option specifies a regular expression that is used to determine whether the
editor should move the text after the cursor to the beginning of the next line when the user
presses the enter key. This is used for closing brackets and parentheses when the user presses
enter and the next character is a closing bracket or parenthesis.

#### Defined in

[input_processors/newline_input_processor.ts:46](https://github.com/kullna/editor/blob/77c45ba/src/input_processors/newline_input_processor.ts#L46)

___

### preserveIdent

• **preserveIdent**: `boolean`

If `preserveIdent` is true, the editor will preserve the indentation of the current line on the
next line when pressing enter.

#### Defined in

[input_processors/newline_input_processor.ts:32](https://github.com/kullna/editor/blob/77c45ba/src/input_processors/newline_input_processor.ts#L32)

___

### tab

• **tab**: `string`

The `tab` option specifies the string that is inserted when the user presses the tab key. This
value is used by the newline processor to indent new lines which require additional indentation
correctly.

#### Defined in

[input_processors/newline_input_processor.ts:53](https://github.com/kullna/editor/blob/77c45ba/src/input_processors/newline_input_processor.ts#L53)
