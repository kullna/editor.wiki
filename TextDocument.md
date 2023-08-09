# Class: TextDocument

A Text Document represents a string of text (the content) along with a "selection".

The selection is represented by an anchor and a focus index (both are indices into the content
string). The anchor index is the index of the side of the selection that was selected first, and
the focus index is the side of the selection that was selected last.

This class is immutable, but contains methods that return a new TextDocument.

You can use these methods to modify the selection, or to modify the content.

When you are done modifying the `TextDocument`, you can commit it to the `TextEditor`, which will
notify the `TextDocument`'s `onContentChanged` or `onSelectionChanged` callbacks (if
appropriate), and ensure that the `TextDocument` is rendered to the screen.

**`See`**

[TextEditor](../wiki/TextEditor) . TextEditor.commitChanges

## Table of contents

### Constructors

- [constructor](../wiki/TextDocument#constructor)

### Properties

- [anchorIndex](../wiki/TextDocument#anchorindex)
- [focusIndex](../wiki/TextDocument#focusindex)
- [text](../wiki/TextDocument#text)
- [textChanged](../wiki/TextDocument#textchanged)

### Accessors

- [characterAfter](../wiki/TextDocument#characterafter)
- [characterBefore](../wiki/TextDocument#characterbefore)
- [dir](../wiki/TextDocument#dir)
- [earliestIndex](../wiki/TextDocument#earliestindex)
- [followingText](../wiki/TextDocument#followingtext)
- [latestIndex](../wiki/TextDocument#latestindex)
- [preceedingText](../wiki/TextDocument#preceedingtext)
- [selectedText](../wiki/TextDocument#selectedtext)
- [type](../wiki/TextDocument#type)

### Methods

- [collapseToEnd](../wiki/TextDocument#collapsetoend)
- [collapseToStart](../wiki/TextDocument#collapsetostart)
- [deleteSelection](../wiki/TextDocument#deleteselection)
- [expandToCoverLines](../wiki/TextDocument#expandtocoverlines)
- [expandToCoverWords](../wiki/TextDocument#expandtocoverwords)
- [insertText](../wiki/TextDocument#inserttext)
- [perceptuallyEquals](../wiki/TextDocument#perceptuallyequals)
- [skipCharacter](../wiki/TextDocument#skipcharacter)
- [skipWord](../wiki/TextDocument#skipword)
- [strictEquals](../wiki/TextDocument#strictequals)

## Constructors

### constructor

• **new TextDocument**(`anchorIndex`, `focusIndex`, `text`, `noSelection?`, `textChanged?`)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `anchorIndex` | `number` | `undefined` |
| `focusIndex` | `number` | `undefined` |
| `text` | `string` | `undefined` |
| `noSelection` | `boolean` | `false` |
| `textChanged` | `boolean` | `false` |

#### Defined in

[text_editor/text_document.ts:68](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L68)

## Properties

### anchorIndex

• `Readonly` **anchorIndex**: `number`

#### Defined in

[text_editor/text_document.ts:69](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L69)

___

### focusIndex

• `Readonly` **focusIndex**: `number`

#### Defined in

[text_editor/text_document.ts:70](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L70)

___

### text

• `Readonly` **text**: `string`

#### Defined in

[text_editor/text_document.ts:71](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L71)

___

### textChanged

• `Readonly` **textChanged**: `boolean` = `false`

#### Defined in

[text_editor/text_document.ts:73](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L73)

## Accessors

### characterAfter

• `get` **characterAfter**(): `string`

#### Returns

`string`

#### Defined in

[text_editor/text_document.ts:64](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L64)

___

### characterBefore

• `get` **characterBefore**(): `string`

#### Returns

`string`

#### Defined in

[text_editor/text_document.ts:60](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L60)

___

### dir

• `get` **dir**(): ``"->"`` \| ``"<-"``

#### Returns

``"->"`` \| ``"<-"``

#### Defined in

[text_editor/text_document.ts:35](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L35)

___

### earliestIndex

• `get` **earliestIndex**(): `number`

#### Returns

`number`

#### Defined in

[text_editor/text_document.ts:76](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L76)

___

### followingText

• `get` **followingText**(): `string`

#### Returns

`string`

#### Defined in

[text_editor/text_document.ts:56](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L56)

___

### latestIndex

• `get` **latestIndex**(): `number`

#### Returns

`number`

#### Defined in

[text_editor/text_document.ts:80](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L80)

___

### preceedingText

• `get` **preceedingText**(): `string`

#### Returns

`string`

#### Defined in

[text_editor/text_document.ts:45](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L45)

___

### selectedText

• `get` **selectedText**(): `string`

#### Returns

`string`

#### Defined in

[text_editor/text_document.ts:49](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L49)

___

### type

• `get` **type**(): ``"none"`` \| ``"caret"`` \| ``"range"``

#### Returns

``"none"`` \| ``"caret"`` \| ``"range"``

#### Defined in

[text_editor/text_document.ts:39](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L39)

## Methods

### collapseToEnd

▸ **collapseToEnd**(): [`TextDocument`](../wiki/TextDocument)

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/text_document.ts:104](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L104)

___

### collapseToStart

▸ **collapseToStart**(): [`TextDocument`](../wiki/TextDocument)

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/text_document.ts:98](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L98)

___

### deleteSelection

▸ **deleteSelection**(): [`TextDocument`](../wiki/TextDocument)

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/text_document.ts:158](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L158)

___

### expandToCoverLines

▸ **expandToCoverLines**(): [`TextDocument`](../wiki/TextDocument)

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/text_document.ts:129](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L129)

___

### expandToCoverWords

▸ **expandToCoverWords**(): [`TextDocument`](../wiki/TextDocument)

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/text_document.ts:145](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L145)

___

### insertText

▸ **insertText**(`text`, `advanceAnchor?`, `advanceFocus?`): [`TextDocument`](../wiki/TextDocument)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `text` | `string` | `undefined` |
| `advanceAnchor` | `boolean` | `true` |
| `advanceFocus` | `boolean` | `true` |

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/text_document.ts:172](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L172)

___

### perceptuallyEquals

▸ **perceptuallyEquals**(`other`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `other` | [`TextDocument`](../wiki/TextDocument) |

#### Returns

`boolean`

#### Defined in

[text_editor/text_document.ts:94](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L94)

___

### skipCharacter

▸ **skipCharacter**(): [`TextDocument`](../wiki/TextDocument)

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/text_document.ts:110](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L110)

___

### skipWord

▸ **skipWord**(): [`TextDocument`](../wiki/TextDocument)

#### Returns

[`TextDocument`](../wiki/TextDocument)

#### Defined in

[text_editor/text_document.ts:116](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L116)

___

### strictEquals

▸ **strictEquals**(`other`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `other` | [`TextDocument`](../wiki/TextDocument) |

#### Returns

`boolean`

#### Defined in

[text_editor/text_document.ts:84](https://github.com/kullna/editor/blob/77c45ba/src/text_editor/text_document.ts#L84)
