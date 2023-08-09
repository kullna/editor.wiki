# Class: TextEditor

The TextEditor class provides a simple API for managing the state of a browser-based text editor.
It is designed to encapsulate the complexities of dealing with DOM APIs for editing text and
managing text selections within a content-editable div.

The TextEditor class represents the state of the editor with the [TextDocument](../wiki/TextDocument) class.

The TextEditor is not responsible for implementing code-editing-specific features such as
automatic indentation, syntax highlighting, etc.

## Implementation

The internal responsibilities of TextEditor largely come in two parts:

- **Normal DOM events** such as `keydown`, `keyup`, etc.
- **The Selection API** for managing text selections in content-editable elements.

Internally, the DOM events are handled by the [TextEditorEventHandler](../wiki/TextEditorEventHandler) class. This class is
responsible for handling DOM events and translating them into higher-level events that are easier
to reason about. For example, the `keydown` event is translated into a
[TextEditorKeyboardEvent](../wiki/TextEditorKeyboardEvent) object, which contains information about the key that was pressed,
whether the shift key was pressed, etc. Clients of a TextEditor must supply an event handler to
handle these events, and the event handler should use our APIs to modify the state of the
TextDocument if needed.

Also internally, The [TextEditorView](../wiki/TextEditorView) class is responsible for rendering the text editor and
mapping the state of the text editor to the DOM.

The TextEditorDocumentBridge class, used within the [TextEditorView](../wiki/TextEditorView) is responsible
for synchronizing the state of the selection within the text editor with the state of the
selection within the document. This is necessary because the selection within the document is
given to us in terms of DOM elements, which do not cleanly correspond to the text editor's
representation of the document in plain text.

This library does not use `execCommand` as it has been deprecated and is not supported in
Firefox. Instead, it uses the Selection API exclusively to manage the selection.

## Roadmap

There are a number of interesting optimizations we may be able to make since we know the exact
delta between the previous document and the current document. For example, we could use knowledge
of the delta to avoid re-rendering the entire document when only a small part of it has changed.

## References

- https://developer.mozilla.org/en-US/docs/Web/API/Selection
- https://developer.mozilla.org/en-US/docs/Web/API/Range

## Table of contents

### Constructors

- [constructor](../wiki/TextEditor#constructor)

### Accessors

- [highlighter](../wiki/TextEditor#highlighter)
- [host](../wiki/TextEditor#host)
- [language](../wiki/TextEditor#language)
- [spellcheck](../wiki/TextEditor#spellcheck)
- [workingDocument](../wiki/TextEditor#workingdocument)

### Methods

- [destroy](../wiki/TextEditor#destroy)
- [overwriteDocument](../wiki/TextEditor#overwritedocument)
- [refresh](../wiki/TextEditor#refresh)

## Constructors

### constructor

• **new TextEditor**(`window`, `parent`, `listener`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `window` | `Window` |
| `parent` | `HTMLElement` |
| `listener` | [`TextEditorEventHandler`](../wiki/TextEditorEventHandler) |

#### Defined in

[text_editor/text_editor.ts:110](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L110)

## Accessors

### highlighter

• `get` **highlighter**(): (`element`: `HTMLElement`) => `void`

#### Returns

`fn`

▸ (`element`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `HTMLElement` |

##### Returns

`void`

#### Defined in

[text_editor/text_editor.ts:97](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L97)

• `set` **highlighter**(`highlighter`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `highlighter` | (`element`: `HTMLElement`) => `void` |

#### Returns

`void`

#### Defined in

[text_editor/text_editor.ts:100](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L100)

___

### host

• `get` **host**(): `HTMLElement`

#### Returns

`HTMLElement`

#### Defined in

[text_editor/text_editor.ts:93](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L93)

___

### language

• `get` **language**(): `string`

#### Returns

`string`

#### Defined in

[text_editor/text_editor.ts:79](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L79)

• `set` **language**(`language`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `language` | `string` |

#### Returns

`void`

#### Defined in

[text_editor/text_editor.ts:82](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L82)

___

### spellcheck

• `get` **spellcheck**(): `boolean`

#### Returns

`boolean`

#### Defined in

[text_editor/text_editor.ts:86](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L86)

• `set` **spellcheck**(`spellcheck`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `spellcheck` | `boolean` |

#### Returns

`void`

#### Defined in

[text_editor/text_editor.ts:89](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L89)

___

### workingDocument

• `get` **workingDocument**(): [`TextDocument`](../wiki/TextDocument)

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/text_editor.ts:72](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L72)

• `set` **workingDocument**(`document`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `document` | [`TextDocument`](../wiki/TextDocument) |

#### Returns

`void`

#### Defined in

[text_editor/text_editor.ts:75](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L75)

## Methods

### destroy

▸ **destroy**(): `void`

#### Returns

`void`

#### Defined in

[text_editor/text_editor.ts:104](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L104)

___

### overwriteDocument

▸ **overwriteDocument**(`newDocument`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `newDocument` | [`TextDocument`](../wiki/TextDocument) |

#### Returns

`void`

#### Defined in

[text_editor/text_editor.ts:117](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L117)

___

### refresh

▸ **refresh**(): `void`

#### Returns

`void`

#### Defined in

[text_editor/text_editor.ts:133](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_editor.ts#L133)
