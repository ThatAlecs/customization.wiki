# `customization.rb`

## Customization Module

The `customization.rb` file defines a Ruby module named `Customization` that provides a set of methods for customizing and formatting text in the terminal. This module offers features like coloring text, applying various text formats, creating text borders, and more.

### Colors

The `COLORS` constant within the module is a hash that maps color names to ANSI escape codes. You can use these codes to change the color of text in the terminal. For example:

```ruby
Customization.color_text("Hello, world!", :red)
```

This will print "Hello, world!" in red text.

Here are some of the predefined colors:

- `:red`
- `:green`
- `:blue`
- `:yellow`
- and many more...

### Formats

The `FORMATS` constant contains ANSI escape codes for applying text formats such as bold, italic, underline, and more. For example:

```ruby
Customization.format_text("Important", :bold)
```

This will display "Important" in bold.

### Text Effects

The module also provides methods for applying various text effects such as text shadow, blinking, and opacity.

### Borders

You can set different text borders using the `BORDERS` constant. These borders can be used to visually separate sections of text. For example:

```ruby
Customization.set_text_border("Section 1", :double)
```

This will create a double horizontal line around "Section 1".

### Text Alignment

`Customization` offers methods to align text both vertically and horizontally. You can center, left-align, right-align, or justify text within a given width.

### Text Length Calculation

The module provides a `visible_length` method to calculate the visible length of text, excluding escape codes.

### Error Handling

In case you provide invalid color, format, or border names, the module raises specific error classes for handling these issues. 

You can also create custom text colors using custom ANSI escape codes if the predefined colors do not meet your needs.

## Examples

Here are some examples of using the module's functions:

```ruby
Customization.color_text("Hello, world!", :green)
Customization.format_text("Important", :underline)
Customization.set_text_border("Section 1", :dashed)
Customization.center_text("Centered Text", 80)
Customization.visible_length("This text has no formatting")
```

# `errors.rb`

## Errors Module

The `errors.rb` file defines a set of custom error classes within the `Customization` module. These error classes are used to handle specific errors related to text customization.

### InvalidColorError

This error is raised when an invalid color is provided as an argument to text customization functions.

### InvalidFormatError

It is raised when an invalid text format is used.

### InvalidFontSizeError

Raised when an invalid font size is provided as an argument.

### InvalidBorderError

This error is raised if an invalid text border style is used.

### InvalidTextEffectError

Raised when an invalid text effect is applied.

### InvalidLetterSpacingError

This error is raised when an invalid letter spacing value is provided.

### InvalidLineSpacingError

It is raised if an invalid line spacing value is used.

### InvalidTextShadowError

This error is raised when an invalid text shadow is specified.

### InvalidBlinkingEffectError

This error is raised when attempting to use the blinking text effect in an unsupported environment.

### InvalidTextOpacityError

Raised when an invalid text opacity value is provided.

## Example

Here is an example of how to use these error classes to handle errors in your code:

```ruby
begin
  Customization.color_text("Hello, world!", :purple) # This will raise an InvalidColorError
rescue Customization::InvalidColorError => e
  puts "Error: #{e.message}"
end
```

These error classes are used to provide meaningful feedback when customizing text in the terminal.


