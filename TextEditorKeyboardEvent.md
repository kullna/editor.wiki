# Class: TextEditorKeyboardEvent

This class is used to wrap a keyboard event and provide a more convenient interface for dealing
with it. It avoids the need to perform string comparisons on key codes in other parts of the
code.

## Table of contents

### Constructors

- [constructor](../wiki/TextEditorKeyboardEvent#constructor)

### Accessors

- [defaultPrevented](../wiki/TextEditorKeyboardEvent#defaultprevented)
- [isArrow](../wiki/TextEditorKeyboardEvent#isarrow)
- [isComposing](../wiki/TextEditorKeyboardEvent#iscomposing)
- [isCopy](../wiki/TextEditorKeyboardEvent#iscopy)
- [isCtrl](../wiki/TextEditorKeyboardEvent#isctrl)
- [isEnter](../wiki/TextEditorKeyboardEvent#isenter)
- [isMutatingInput](../wiki/TextEditorKeyboardEvent#ismutatinginput)
- [isPaste](../wiki/TextEditorKeyboardEvent#ispaste)
- [isRedo](../wiki/TextEditorKeyboardEvent#isredo)
- [isShift](../wiki/TextEditorKeyboardEvent#isshift)
- [isTab](../wiki/TextEditorKeyboardEvent#istab)
- [isUndo](../wiki/TextEditorKeyboardEvent#isundo)
- [keyCode](../wiki/TextEditorKeyboardEvent#keycode)

### Methods

- [preventDefault](../wiki/TextEditorKeyboardEvent#preventdefault)
- [stopPropagation](../wiki/TextEditorKeyboardEvent#stoppropagation)

## Constructors

### constructor

• **new TextEditorKeyboardEvent**(`event`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `KeyboardEvent` |

#### Defined in

[text_editor/dom/keyboard_event.ts:23](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L23)

## Accessors

### defaultPrevented

• `get` **defaultPrevented**(): `boolean`

True if the default action of the event has been prevented.

#### Returns

`boolean`

True if the default action of the event has been prevented.

#### Defined in

[text_editor/dom/keyboard_event.ts:40](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L40)

___

### isArrow

• `get` **isArrow**(): `boolean`

True if the event represents one of the 'arrow' key press.

#### Returns

`boolean`

True if the event represents one of the 'arrow' key press.

#### Defined in

[text_editor/dom/keyboard_event.ts:163](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L163)

___

### isComposing

• `get` **isComposing**(): `boolean`

True if the event is fired within a composition session.

#### Returns

`boolean`

True if the event is fired within a composition session.

#### Defined in

[text_editor/dom/keyboard_event.ts:136](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L136)

___

### isCopy

• `get` **isCopy**(): `boolean`

True if the given event represents a standard 'copy' keyboard sequence.

#### Returns

`boolean`

True if the given event represents a standard 'copy' keyboard sequence.

#### Defined in

[text_editor/dom/keyboard_event.ts:96](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L96)

___

### isCtrl

• `get` **isCtrl**(): `boolean`

True if the given event contains a 'ctrl' key.

#### Returns

`boolean`

True if the given event contains a 'ctrl' key.

#### Defined in

[text_editor/dom/keyboard_event.ts:69](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L69)

___

### isEnter

• `get` **isEnter**(): `boolean`

True if the event represents an 'enter' key press.

#### Returns

`boolean`

True if the event represents an 'enter' key press.

#### Defined in

[text_editor/dom/keyboard_event.ts:145](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L145)

___

### isMutatingInput

• `get` **isMutatingInput**(): `boolean`

True if the event represents a keyboard sequence that is likely going to mutate the contents of
the editor directly in some way and should be recorded in the undo/redo history. If this method
ever returns false for a keyboard sequence that does mutate the editor, the undo/redo history
will be corrupted.

#### Returns

`boolean`

True if the event represents a keyboard sequence that is likely going to mutate the
  contents of the editor directly.

#### Defined in

[text_editor/dom/keyboard_event.ts:118](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L118)

___

### isPaste

• `get` **isPaste**(): `boolean`

True if the given event represents a standard 'paste' keyboard sequence.

#### Returns

`boolean`

True if the given event represents a standard 'paste' keyboard sequence.

#### Defined in

[text_editor/dom/keyboard_event.ts:105](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L105)

___

### isRedo

• `get` **isRedo**(): `boolean`

True if the given event represents a standard 'redo' keyboard sequence.

#### Returns

`boolean`

True if the given event represents a standard 'redo' keyboard sequence.

#### Defined in

[text_editor/dom/keyboard_event.ts:87](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L87)

___

### isShift

• `get` **isShift**(): `boolean`

True if the given event contains a 'shift' key.

#### Returns

`boolean`

True if the given event contains a 'shift' key.

#### Defined in

[text_editor/dom/keyboard_event.ts:60](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L60)

___

### isTab

• `get` **isTab**(): `boolean`

True if the event represents a 'tab' key press.

#### Returns

`boolean`

True if the event represents a 'tab' key press.

#### Defined in

[text_editor/dom/keyboard_event.ts:154](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L154)

___

### isUndo

• `get` **isUndo**(): `boolean`

True if the given event represents a standard 'undo' keyboard sequence.

#### Returns

`boolean`

True if the given event represents a standard 'undo' keyboard sequence.

#### Defined in

[text_editor/dom/keyboard_event.ts:78](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L78)

___

### keyCode

• `get` **keyCode**(): `string`

Obtains the key code from a keyboard event. All key codes are converted to uppercase.

#### Returns

`string`

Obtains the key code from a keyboard event (uppercase).

#### Defined in

[text_editor/dom/keyboard_event.ts:49](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L49)

## Methods

### preventDefault

▸ **preventDefault**(): `void`

Prevents the default action of the event.

#### Returns

`void`

#### Defined in

[text_editor/dom/keyboard_event.ts:26](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L26)

___

### stopPropagation

▸ **stopPropagation**(): `void`

Stops the propagation of the event.

#### Returns

`void`

#### Defined in

[text_editor/dom/keyboard_event.ts:31](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/dom/keyboard_event.ts#L31)
