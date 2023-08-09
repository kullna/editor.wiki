# Interface: TextEditorEventHandler

When an `EditorDOMEventHandler` categorizes an event from the DOM, it will call the corresponding
method on this interface. There are three general categories of events:

- Clipboard Events
- Special Keyboard Events
- Undo/Redo
- Scrolling
- Selection Changes

The method names are all imperative verbs because they are intended to be commands to the editor.

## Table of contents

### Methods

- [contentChanged](../wiki/TextEditorEventHandler#contentchanged)
- [cut](../wiki/TextEditorEventHandler#cut)
- [enter](../wiki/TextEditorEventHandler#enter)
- [insert](../wiki/TextEditorEventHandler#insert)
- [keydown](../wiki/TextEditorEventHandler#keydown)
- [paste](../wiki/TextEditorEventHandler#paste)
- [redo](../wiki/TextEditorEventHandler#redo)
- [scroll](../wiki/TextEditorEventHandler#scroll)
- [selectionChanged](../wiki/TextEditorEventHandler#selectionchanged)
- [tab](../wiki/TextEditorEventHandler#tab)
- [undo](../wiki/TextEditorEventHandler#undo)

## Methods

### contentChanged

▸ **contentChanged**(): `void`

#### Returns

`void`

#### Defined in

[text_editor/dom/event_handler.ts:101](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L101)

___

### cut

▸ **cut**(`event`): `void`

Called when the user presses the "cut" key combination.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `ClipboardEvent` | The clipboard event. |

#### Returns

`void`

#### Defined in

[text_editor/dom/event_handler.ts:39](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L39)

___

### enter

▸ **enter**(`event`): `boolean`

Called when the user presses the "enter" key.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`TextEditorKeyboardEvent`](../wiki/TextEditorKeyboardEvent) |

#### Returns

`boolean`

Whether the default behavior should be prevented.

#### Defined in

[text_editor/dom/event_handler.ts:63](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L63)

___

### insert

▸ **insert**(`event`): `void`

Called after the user inserted text.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`TextEditorKeyboardEvent`](../wiki/TextEditorKeyboardEvent) |

#### Returns

`void`

#### Defined in

[text_editor/dom/event_handler.ts:76](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L76)

___

### keydown

▸ **keydown**(`event`): `boolean`

Called when the user is about to insert text. If clients want to prevent the default behavior,
they should call `event.preventDefault()`. This will prevent the text from being inserted. If
clients want to insert different text, they should call `insertText(text)` with the text they
want to insert then call `event.preventDefault()`.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`TextEditorKeyboardEvent`](../wiki/TextEditorKeyboardEvent) |

#### Returns

`boolean`

Whether the default behavior should be prevented.

#### Defined in

[text_editor/dom/event_handler.ts:73](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L73)

___

### paste

▸ **paste**(`event`): `void`

Called when the user presses the "paste" key combination.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | `ClipboardEvent` | The clipboard event. |

#### Returns

`void`

#### Defined in

[text_editor/dom/event_handler.ts:46](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L46)

___

### redo

▸ **redo**(): `void`

Called when the user presses the "redo" key combination.

#### Returns

`void`

#### Defined in

[text_editor/dom/event_handler.ts:84](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L84)

___

### scroll

▸ **scroll**(`element`): `void`

Called when the user scrolls the editor.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `element` | `HTMLElement` | The element that was scrolled. |

#### Returns

`void`

#### Defined in

[text_editor/dom/event_handler.ts:93](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L93)

___

### selectionChanged

▸ **selectionChanged**(): `void`

#### Returns

`void`

#### Defined in

[text_editor/dom/event_handler.ts:98](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L98)

___

### tab

▸ **tab**(`event`): `boolean`

Called when the user presses the "tab" key (possibly while holding shift).

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `event` | [`TextEditorKeyboardEvent`](../wiki/TextEditorKeyboardEvent) | The keyboard event. |

#### Returns

`boolean`

Whether the default behavior should be prevented.

#### Defined in

[text_editor/dom/event_handler.ts:56](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L56)

___

### undo

▸ **undo**(): `void`

Called when the user presses the "undo" key combination.

#### Returns

`void`

#### Defined in

[text_editor/dom/event_handler.ts:81](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/event_handler.ts#L81)
