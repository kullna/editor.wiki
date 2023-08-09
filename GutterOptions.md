# Interface: GutterOptions

Options for the gutter which contains line numbers and their accessories.

## Table of contents

### Properties

- [class](../wiki/GutterOptions#class)
- [customizer](../wiki/GutterOptions#customizer)
- [dir](../wiki/GutterOptions#dir)
- [width](../wiki/GutterOptions#width)

## Properties

### class

• `Optional` **class**: `string`

A class to add to the gutter div in the DOM.

**`Remarks`**

The dir is always set to 'ltr' or 'rtl' depending on the editor's direction because we don't
  want the document's direction to change the gutter's direction. LTR code is always read left
  to right, and RTL code is always read right to left. This is true regardless of the
  document's direction.

#### Defined in

[gutter/gutter.ts:45](https://github.com/kullna/editor/blob/77c45ba/src/gutter/gutter.ts#L45)

___

### customizer

• `Optional` **customizer**: [`GutterLineNumberCustomizer`](../wiki/Exports#gutterlinenumbercustomizer)

A function that can be used to customize the gutter line numbers (and their accessories).

#### Defined in

[gutter/gutter.ts:48](https://github.com/kullna/editor/blob/77c45ba/src/gutter/gutter.ts#L48)

___

### dir

• **dir**: ``"ltr"`` \| ``"rtl"``

The side of the editor to place the gutter on.

#### Defined in

[gutter/gutter.ts:34](https://github.com/kullna/editor/blob/77c45ba/src/gutter/gutter.ts#L34)

___

### width

• **width**: `string`

The width of the gutter.

#### Defined in

[gutter/gutter.ts:31](https://github.com/kullna/editor/blob/77c45ba/src/gutter/gutter.ts#L31)
