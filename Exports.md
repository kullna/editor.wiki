# @kullna/editor - v0.1.2

## Table of contents

### Classes

- [TextDocument](../wiki/TextDocument)
- [TextEditor](../wiki/TextEditor)
- [TextEditorKeyboardEvent](../wiki/TextEditorKeyboardEvent)
- [TextEditorView](../wiki/TextEditorView)

### Interfaces

- [GutterLineElement](../wiki/GutterLineElement)
- [GutterOptions](../wiki/GutterOptions)
- [InputProcessorArgs](../wiki/InputProcessorArgs)
- [KeydownProcessorOptions](../wiki/KeydownProcessorOptions)
- [KullnaEditor](../wiki/KullnaEditor)
- [NewlineProcessorOptions](../wiki/NewlineProcessorOptions)
- [Options](../wiki/Options)
- [TabProcessorOptions](../wiki/TabProcessorOptions)
- [TextEditorEventHandler](../wiki/TextEditorEventHandler)

### Type Aliases

- [GutterLineNumberCustomizer](../wiki/Exports#gutterlinenumbercustomizer)
- [InputProcessor](../wiki/Exports#inputprocessor)

### Variables

- [Processors](../wiki/Exports#processors)

### Functions

- [createEditor](../wiki/Exports#createeditor)

## Type Aliases

### GutterLineNumberCustomizer

Ƭ **GutterLineNumberCustomizer**: (`lineNumber`: `number`, `element`: [`GutterLineElement`](../wiki/GutterLineElement)) => `void`

#### Type declaration

▸ (`lineNumber`, `element`): `void`

This is the type of function that can be passed to the Gutter options which provides callers a
chance to customize gutter appearance and behavior signifigantly.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `lineNumber` | `number` | This is the actual index (+1) of the line in the text of the editor. |
| `element` | [`GutterLineElement`](../wiki/GutterLineElement) | The DOM elements representing the line number. |

##### Returns

`void`

#### Defined in

[gutter/gutter.ts:73](https://github.com/kullna/editor/blob/77c45ba/src/gutter/gutter.ts#L73)

___

### InputProcessor

Ƭ **InputProcessor**: (`selection`: [`TextEditor`](../wiki/TextEditor), `args`: [`InputProcessorArgs`](../wiki/InputProcessorArgs)) => `boolean`

#### Type declaration

▸ (`selection`, `args`): `boolean`

# Input Processors

Input processors handle keyboard input from the user; like what happens when the tab or enter
keys are pressed.

Processors can be used to insert additional text and control the cursor; which makes implementing
a wide variety of behaviors possible. For example, the default tab processor inserts spaces when
the tab key is pressed, and the default newline processor inserts a newline and indents the
cursor to the same level as the previous line. Input processors are functions that control how
the editor responds to textual input. They have the ability to mutate the editor's code and
selection state, and to prevent the default behavior from executing.

**There are some functions the editor performs that are not controlled by input processors:**

- **Undo/Redo**: The editor maintains its own undo/redo stack and handles undo/redo events
  internally, and it captures the `Ctrl+Z` and `Ctrl+Shift+Z` key combinations to trigger these.
- **Cut/Paste**: The editor captures the `Ctrl+X` and `Ctrl+V` key combinations to trigger these.

**There are three types of input processors:**

- `KeydownProcessor` - Invoked whenever the user presses a key while the editor is focused and the
  key is not a special key (e.g. `Enter`, `Tab`, `Backspace`, etc.).
- `TabProcessor` - Invoked whenever the user presses the `Tab` key while the editor is focused.
- `EnterProcessor` - Invoked whenever the user presses the `Enter` key while the editor is focused.

Please see [Processors](../wiki/Exports#processors) for more information.

**All Input Processors receive two parameters:**

- `editor: TextEditor` - Allows processors to mutate the document or the cursor.
- `args: InputProcessorArgs` - Arguments which include `event: TextEditorKeyboardEvent` which
  contains the key that was pressed, the key code, and other information.

Please see [TextEditor](../wiki/TextEditor) for more information about the editor API. Please see
[InputProcessorArgs](../wiki/InputProcessorArgs) for more information about the arguments passed to processors.

## Developing an Input Processor

**Here's a template for creating an input processor.** The template is the same no matter which
type of processor you're creating:

```js
import {
    InputProcessorArgs,
    TextEditor,
    InputProcessor
} from '@kullna/editor';

export interface MyOptions {
    // ... Create an interface for your options ...
}

// Create a function that returns an InputProcessor:
export function createMyProcessor(options: MyOptions): InputProcessor {
    return (editor: TextEditor, args: InputProcessorArgs): boolean => {
        // ... Use the Editor to manipulate the code and selection ...
        editor.type('\n');
        // ... If you've handled the event, return true ...
        return true;
        // ... If you still want the event to be handled by the editor, return false ...
    };
}
```

Once you've created your input processor, you can register it with the editor when you create it:

```js
import {
    createMyProcessor
} from './my-processor';
...
const editor = KullnaEditor.createEditor(element, {
    // ... Editor options ...
    language = 'javascript',
    highlight: hljs.highlightElement,
    enterProcessor: {
         replacement: createMyProcessor({
               // ... Pass your options here ...
            })
   }
});
```

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `selection` | [`TextEditor`](../wiki/TextEditor) | The API for making changes in the editor. |
| `args` | [`InputProcessorArgs`](../wiki/InputProcessorArgs) | - |

##### Returns

`boolean`

`true` if the processor handled the event, `false` otherwise. (When 'true' is returned,
  the event is not propagated to other processors.)

#### Defined in

[input_processors/input_processor.ts:131](https://github.com/kullna/editor/blob/77c45ba/src/input_processors/input_processor.ts#L131)

## Variables

### Processors

• `Const` **Processors**: `Object`

These are the default [InputProcessor](../wiki/Exports#inputprocessor) implementations used by the editor.

If you create your own input processor, you can still incorporate these processors into your own
processor. Please see [InputProcessor](../wiki/Exports#inputprocessor) for more information about Input Processors in
general.

## Types of Processors

### KeydownProcessor

The keydown processor is invoked whenever the user presses a key while the editor is focused and
the key is not a special key (e.g. `Enter`, `Tab`, `Backspace`, etc.). Close parentheses and
brackets are automatically inserted by the default processor.

If you want to chain your behavior with the default behavior, you can call the default processor
from your processor:

```js
import {
    createDefaultInputFilterProcessor
} from '@kullna/editor';
...
export
function createMyProcessor(options: MyOptions): InputProcessor {
    const defaultProcessor = createDefaultInputFilterProcessor();
    return (e: EditorKeyboardEvent, selection: SelectionManager): boolean => {
        if (defaultProcessor(e, selection)) return true;
        // ... Your code here ...
    };
}
```

💡 **Tip:** In the case of the InputFilter processor, allowing the default processor to handle
the event first is usually the desired behavior since you'll want your changes to be additive to
the default behavior and we can check that the default processor doesn't already handle the event
by checking its return value.

### TabProcessor

The tab processor is invoked whenever the user presses the `Tab` key while the editor is focused.
The default processor is responsible for inserting the user-configured tab string, and for
handling ranges of selected text and the `Shift` key.

If you want to chain your behavior with the default behavior, you can call the default processor
from your processor:

```js
import {
    createDefaultTabProcessor
} from '@kullna/editor';
...
export
function createMyProcessor(options: MyOptions): InputProcessor {
    const defaultProcessor = createDefaultTabProcessor({
        tab: '  '
    });
    return (e: EditorKeyboardEvent, selection: SelectionManager): boolean => {
        // ... Your code here ...
        if (e.isCtrl) {
            // ... Handle Ctrl+Tab ...
            return true;
        }

        return defaultProcessor(e, selection);
    };
}
```

💡 **Tip:** Unlike in the case of the InputFilter processor, custom tab processors usually want
to handle the event first since they usually want to replace the default behavior in some way. So
the above example shows the opposite order of execution.

### NewlineProcessor

The newline processor is invoked whenever the user presses the `Enter` key while the editor is
focused. The default processor is responsible for inserting the newline character, and for
handling auto-indentation. It does this by looking at the previous line and inserting the same
number of leading spaces. If the previous line ends with an open bracket, it will insert an
additional level of indentation.

If you want to chain your behavior with the default behavior, you can call the default processor
from your processor:

```js
import {
    createDefaultEnterProcessor
} from '@kullna/editor';
...
export
function createMyProcessor(options: MyOptions): InputProcessor {
    const defaultProcessor = createDefaultInputFilterProcessor();
    return (e: EditorKeyboardEvent, selection: SelectionManager): boolean => {
        // ... Your code here ...
        if (e.isCtrl) {
            // ... Handle Ctrl+Enter ...
            return true;
        }

        return defaultProcessor(e, selection);
    };
}
```

#### Type declaration

| Name | Type |
| :------ | :------ |
| `keydown` | (`opts`: `Partial`<[`KeydownProcessorOptions`](../wiki/KeydownProcessorOptions)\>) => [`InputProcessor`](../wiki/Exports#inputprocessor) |
| `newline` | (`opts`: `Partial`<[`NewlineProcessorOptions`](../wiki/NewlineProcessorOptions)\>) => [`InputProcessor`](../wiki/Exports#inputprocessor) |
| `tab` | (`opts`: `Partial`<[`TabProcessorOptions`](../wiki/TabProcessorOptions)\>) => [`InputProcessor`](../wiki/Exports#inputprocessor) |

#### Defined in

[input_processors/index.ts:130](https://github.com/kullna/editor/blob/77c45ba/src/input_processors/index.ts#L130)

## Functions

### createEditor

▸ **createEditor**(`parent`, `opt?`): [`KullnaEditor`](../wiki/KullnaEditor)

Creates a new editor instance.

Here is a typical example of how to create an editor:

```js
const element = document.getElementById('editor');
const editor = KullnaEditor.createEditor(element, {
  tab: '  ',
  spellcheck: false,
  highlight: hljs.highlightElement,
  gutter: {
    width: '55px'
  }
});
```

For a comprehensive examples of the options and how to use them, see the [Options](../wiki/Options)
interface.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `parent` | `HTMLElement` | The parent element to which the editor will be appended. |
| `opt` | `Partial`<[`Options`](../wiki/Options)\> | Options for the editor. |

#### Returns

[`KullnaEditor`](../wiki/KullnaEditor)

A new editor instance.

#### Defined in

[index.ts:175](https://github.com/kullna/editor/blob/77c45ba/src/index.ts#L175)
