# Class: TextEditorView

The `EditorDOMEventHandler` is responsible for monitoring DOM events on the editor, and
simplifying what those events mean in the context of a code editor.

This separation of responsibilities lets us construct an editor from composition. The
`EditorEventSource` is a component that lets the `Editor` class focus on the logic of the editor
without worrying about the DOM, and provides the source of input to the editor.

## Table of contents

### Constructors

- [constructor](../wiki/TextEditorView#constructor)

### Properties

- [highlighter](../wiki/TextEditorView#highlighter)

### Accessors

- [dir](../wiki/TextEditorView#dir)
- [document](../wiki/TextEditorView#document)
- [gutterWidth](../wiki/TextEditorView#gutterwidth)
- [host](../wiki/TextEditorView#host)
- [language](../wiki/TextEditorView#language)
- [spellchecking](../wiki/TextEditorView#spellchecking)

### Methods

- [destroy](../wiki/TextEditorView#destroy)
- [selection](../wiki/TextEditorView#selection)
- [setDocumentUnchecked](../wiki/TextEditorView#setdocumentunchecked)

## Constructors

### constructor

• **new TextEditorView**(`window`, `parent`, `listener`, `onWorkingVersionChanged`)

Creates a new `EditorEventSource`.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `window` | `Window` | The window object. |
| `parent` | `HTMLElement` | The host element. |
| `listener` | [`TextEditorEventHandler`](../wiki/TextEditorEventHandler) | The handler that will receive the events. |
| `onWorkingVersionChanged` | (`document`: [`TextDocument`](../wiki/TextDocument)) => `void` | The handler that will be called when the working version of the document changes. |

#### Defined in

[text_editor/dom/view.ts:239](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L239)

## Properties

### highlighter

• **highlighter**: (`element`: `HTMLElement`) => `void`

#### Type declaration

▸ (`element`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `element` | `HTMLElement` |

##### Returns

`void`

#### Defined in

[text_editor/dom/view.ts:123](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L123)

## Accessors

### dir

• `get` **dir**(): ``"ltr"`` \| ``"rtl"``

#### Returns

``"ltr"`` \| ``"rtl"``

#### Defined in

[text_editor/dom/view.ts:156](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L156)

• `set` **dir**(`dir`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `dir` | ``"ltr"`` \| ``"rtl"`` |

#### Returns

`void`

#### Defined in

[text_editor/dom/view.ts:159](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L159)

___

### document

• `get` **document**(): [`TextDocument`](../wiki/TextDocument)

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/dom/view.ts:70](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L70)

• `set` **document**(`document`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `document` | [`TextDocument`](../wiki/TextDocument) |

#### Returns

`void`

#### Defined in

[text_editor/dom/view.ts:73](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L73)

___

### gutterWidth

• `get` **gutterWidth**(): `string`

#### Returns

`string`

#### Defined in

[text_editor/dom/view.ts:168](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L168)

• `set` **gutterWidth**(`width`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `width` | `string` |

#### Returns

`void`

#### Defined in

[text_editor/dom/view.ts:171](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L171)

___

### host

• `get` **host**(): `HTMLElement`

#### Returns

`HTMLElement`

#### Defined in

[text_editor/dom/view.ts:223](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L223)

___

### language

• `get` **language**(): `string`

#### Returns

`string`

#### Defined in

[text_editor/dom/view.ts:126](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L126)

• `set` **language**(`lang`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `lang` | `string` |

#### Returns

`void`

#### Defined in

[text_editor/dom/view.ts:129](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L129)

___

### spellchecking

• `get` **spellchecking**(): `boolean`

#### Returns

`boolean`

#### Defined in

[text_editor/dom/view.ts:137](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L137)

• `set` **spellchecking**(`spellcheck`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `spellcheck` | `boolean` |

#### Returns

`void`

#### Defined in

[text_editor/dom/view.ts:140](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L140)

## Methods

### destroy

▸ **destroy**(): `void`

Removes all event listeners from the DOM element.

#### Returns

`void`

#### Defined in

[text_editor/dom/view.ts:364](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L364)

___

### selection

▸ **selection**(): `Selection`

#### Returns

`Selection`

#### Defined in

[text_editor/dom/view.ts:218](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L218)

___

### setDocumentUnchecked

▸ **setDocumentUnchecked**(`document`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `document` | [`TextDocument`](../wiki/TextDocument) |

#### Returns

`void`

#### Defined in

[text_editor/dom/view.ts:93](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/view.ts#L93)
