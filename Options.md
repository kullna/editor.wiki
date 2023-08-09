# Interface: Options

These are the options for configuring the editor when calling `KullnaEditor`.[createEditor](../wiki/Exports#createeditor).

Here's a comprehensive example of how to use these options:

```js
const element = document.getElementById('editor');
const editor = KullnaEditor.createEditor(element, {
    window,
    dir: 'ltr',
    tab: '  ',
    onUpdate: () => {
        // Handle changes to the editor's text
    },
    spellcheck: false,
    language: 'javascript',
    highlight: hljs.highlightElement,
    highlightDebounceMs: 30,
    historyDebounceMs: 300,
    gutter: {
        width: '55px',
        dir: 'ltr',
        class: 'gutter',
        customizer: (line, element) => {
            // Customize the line numbers in the gutter
        },
    },
    tabProcessor: {
        replacement: KullnaEditor.Processors.tab({...
        })
    },
    enterProcessor: {
        indentOn: /[({\[]$/,
        moveToNewLine: /^[)}\]]/,
        preserveIndent: true,
        replacement ? : KullnaEditor.Processors.enter({...
        })
    },
    keydownProcessor: {
        autoCloseBrackets: true,
        replacement: KullnaEditor.Processors.keydown({...
        })
    }
});
```

## Implementation Notes

Be careful when changing these options, as they may break existing clients.

- Adding a new required option will break existing clients.
- Changing the default value of an option could break existing clients.

This interface exists as a way of documenting the options that are available to the editor and to
isolate the public API from the implementation details of the editor. There is where we care
about things like backwards compatibility - and, in the case that we do break backwards
compatibility, we can do so in a controlled way (by bumping the major version number, documenting
the change in the release notes, and throw an error with fix instructions if we can detect such a
case).

## Hierarchy

- `Partial`<`EditorOptions`\>

  ↳ **`Options`**

## Table of contents

### Properties

- [dir](../wiki/Options#dir)
- [gutter](../wiki/Options#gutter)
- [highlight](../wiki/Options#highlight)
- [highlightDebounceMs](../wiki/Options#highlightdebouncems)
- [historyDebounceMs](../wiki/Options#historydebouncems)
- [keydownProcessor](../wiki/Options#keydownprocessor)
- [language](../wiki/Options#language)
- [newlineProcessor](../wiki/Options#newlineprocessor)
- [onUpdate](../wiki/Options#onupdate)
- [spellcheck](../wiki/Options#spellcheck)
- [tab](../wiki/Options#tab)
- [tabProcessor](../wiki/Options#tabprocessor)
- [window](../wiki/Options#window)

## Properties

### dir

• `Optional` **dir**: ``"ltr"`` \| ``"rtl"``

The `dir` option specifies the direction of prevailing script used in the editor.

#### Inherited from

Partial.dir

#### Defined in

[editor.ts:76](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L76)

___

### gutter

• `Optional` **gutter**: `Partial`<[`GutterOptions`](../wiki/GutterOptions)\>

The `gutter` option specifies options for the gutter and line numbers.

#### Inherited from

Partial.gutter

#### Defined in

[editor.ts:108](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L108)

___

### highlight

• `Optional` **highlight**: (`e`: `HTMLElement`) => `void`

#### Type declaration

▸ (`e`): `void`

The `highlight` option specifies a function that is called when the editor is updated. The
function is passed the editor element and can be used to highlight the code.

##### Parameters

| Name | Type |
| :------ | :------ |
| `e` | `HTMLElement` |

##### Returns

`void`

#### Inherited from

Partial.highlight

#### Defined in

[editor.ts:114](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L114)

___

### highlightDebounceMs

• `Optional` **highlightDebounceMs**: `number`

The amount of time in milliseconds to wait before calling the highlight function.

**`Default`**

```ts
30
```

#### Inherited from

Partial.highlightDebounceMs

#### Defined in

[editor.ts:98](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L98)

___

### historyDebounceMs

• `Optional` **historyDebounceMs**: `number`

The amount of time in milliseconds to wait before updating the undo/redo history when typing.

**`Default`**

```ts
300
```

#### Inherited from

Partial.historyDebounceMs

#### Defined in

[editor.ts:105](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L105)

___

### keydownProcessor

• **keydownProcessor**: `Partial`<{ `autoCloseBrackets`: `boolean` ; `replacement?`: [`InputProcessor`](../wiki/Exports#inputprocessor)  }\>

The input filter processor's options.

#### Defined in

[index.ts:139](https://github.com/kullna/editor/blob/77c45ba/src/index.ts#L139)

___

### language

• `Optional` **language**: `string`

The `language` option specifies the language that is used for syntax highlighting. It does this
by adding a class named "language-[language]" to the editor's content element.

**`Default`**

```ts
'text'
```

#### Inherited from

Partial.language

#### Defined in

[editor.ts:84](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L84)

___

### newlineProcessor

• **newlineProcessor**: `Partial`<{ `indentOn`: `RegExp` ; `moveToNewLine`: `RegExp` ; `preserveIdent`: `boolean` ; `replacement?`: [`InputProcessor`](../wiki/Exports#inputprocessor)  }\>

The newline processor's options.

#### Defined in

[index.ts:114](https://github.com/kullna/editor/blob/77c45ba/src/index.ts#L114)

___

### onUpdate

• `Optional` **onUpdate**: (`code`: `string`) => `void`

#### Type declaration

▸ (`code`): `void`

The `onUpdate` option specifies a function that is called when the editor is updated. The
function is passed the new code.

##### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `code` | `string` | The new code. |

##### Returns

`void`

#### Inherited from

Partial.onUpdate

#### Defined in

[editor.ts:122](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L122)

___

### spellcheck

• `Optional` **spellcheck**: `boolean`

The `spellcheck` option specifies whether the editor should spellcheck the text.

**`Default`**

```ts
false
```

#### Inherited from

Partial.spellcheck

#### Defined in

[editor.ts:91](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L91)

___

### tab

• **tab**: `string`

The `tab` option specifies the string that is inserted when the user presses the tab key.

#### Defined in

[index.ts:105](https://github.com/kullna/editor/blob/77c45ba/src/index.ts#L105)

___

### tabProcessor

• **tabProcessor**: `Object`

The tab processor's options.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `replacement?` | [`InputProcessor`](../wiki/Exports#inputprocessor) | The replacement for the tab processor. |

#### Defined in

[index.ts:108](https://github.com/kullna/editor/blob/77c45ba/src/index.ts#L108)

___

### window

• `Optional` **window**: `Window` & typeof `globalThis`

If `window` is defined, the editor will use the given window instead of the global `window`
object.

**`Default`**

```ts
'Global window object'
```

#### Inherited from

Partial.window

#### Defined in

[editor.ts:73](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L73)
