# Interface: GutterLineElement

Each gutter line is composed of a wrapper, a line number span, and an accessory span.

## Table of contents

### Properties

- [accessorySpan](../wiki/GutterLineElement#accessoryspan)
- [gutterLineWrapper](../wiki/GutterLineElement#gutterlinewrapper)
- [lineNumberSpan](../wiki/GutterLineElement#linenumberspan)

## Properties

### accessorySpan

• **accessorySpan**: `HTMLElement`

The accessory span is basically designed to be a place to put icons signifying a breakpoint or
bookmark or whatever have you exist on that line.

#### Defined in

[gutter/gutter.ts:63](https://github.com/kullna/editor/blob/77c45ba/src/gutter/gutter.ts#L63)

___

### gutterLineWrapper

• **gutterLineWrapper**: `HTMLElement`

Wraps all of the children while, in total, represent a line number in the gutter.

#### Defined in

[gutter/gutter.ts:54](https://github.com/kullna/editor/blob/77c45ba/src/gutter/gutter.ts#L54)

___

### lineNumberSpan

• **lineNumberSpan**: `HTMLElement`

Hosts the actual line number text.

#### Defined in

[gutter/gutter.ts:57](https://github.com/kullna/editor/blob/77c45ba/src/gutter/gutter.ts#L57)
