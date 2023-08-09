# Interface: KullnaEditor

## A small but feature-rich code editor for the web.

Create a new editor instance using the [createEditor](../wiki/Exports#createeditor) function:

## Table of contents

### Accessors

- [code](../wiki/KullnaEditor#code)

### Methods

- [destroy](../wiki/KullnaEditor#destroy)
- [onUpdate](../wiki/KullnaEditor#onupdate)

## Accessors

### code

• `get` **code**(): `string`

Gets or sets the current text content of the editor.

#### Returns

`string`

#### Defined in

[editor.ts:47](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L47)

• `set` **code**(`code`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `code` | `string` |

#### Returns

`void`

#### Defined in

[editor.ts:48](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L48)

## Methods

### destroy

▸ **destroy**(): `void`

Removes elements from the DOM and releases all DOM event hooks.

#### Returns

`void`

#### Defined in

[editor.ts:59](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L59)

___

### onUpdate

▸ **onUpdate**(`callback`): `void`

Changes the function to be called when the editor's text content is updated.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | (`code`: `string`) => `void` | The callback to invoke when the editor's text content is updated. The callback is not invoked when the editor's text content is updated via the `code` property. |

#### Returns

`void`

#### Defined in

[editor.ts:56](https://github.com/kullna/editor/blob/77c45ba/src/editor.ts#L56)
