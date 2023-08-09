# Interface: InputProcessorArgs

The arguments passed to an [InputProcessor](../wiki/Exports#inputprocessor).

Please see the documentation in [InputProcessor](../wiki/Exports#inputprocessor) for more information.

## Implementation Notes

Right now this is just the keyboard event that triggered the processor, but in the future it
might be extended with more information. This interface allows us to do that without breaking
existing processors.

## Table of contents

### Properties

- [event](../wiki/InputProcessorArgs#event)

## Properties

### event

• **event**: [`TextEditorKeyboardEvent`](../wiki/TextEditorKeyboardEvent)

The keyboard event that triggered the processor.

**`Remarks`**

This field contains the key that was pressed, the key code, and other information. So if you're
  building an input processor that needs to know what key was pressed, you can access that
  information here.

#### Defined in

[input_processors/input_processor.ts:39](https://github.com/kullna/editor/blob/77c45ba/src/input_processors/input_processor.ts#L39)
