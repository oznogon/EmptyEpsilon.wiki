<!-- Revisit when PRs #2666 and #2668 are merged -->

**INCOMPLETE WORK IN PROGRESS**

> GUI theming is an experimental feature under active development. If you're using development builds, even recent information in this document might be outdated.

**GUI theming** allows you to modify the appearance of some parts of the EmptyEpsilon user interface without editing the game's source code.

## Define a GUI theme

The default theme is defined in the `resources/gui/default.theme.txt` file. For an example, see the [`default.theme.txt`](https://github.com/oznogon/EmptyEpsilon/blob/oz-fork/resources/gui/default.theme.txt) file in this repository.

A theme definition file contains settings for elements of the user interface, such as buttons, panels, text boxes, etc.

Every theme must have at least `base` and `bold` elements, each with a `font` property. For example, `default.theme.txt` includes:

```
[base] {
    font: gui/fonts/BigShouldersDisplay-SemiBold.ttf

    [bold] {
        font: gui/fonts/BigShouldersDisplay-ExtraBold.ttf
    }
}
```

### Selecting element types

An element type is selected by its name, such as `button`. This appears in the theme definition file wrapped in square brackets and followed by an opening curly bracket:

```
[button] {
    ...
}
```

An element might have child elements of its own, designated by a dot (`.`) followed by the child element's name.

For example:

- a `button` element's child elements include `toggle` and appears in the theme definition file as `button.toggle`
- `button.toggle` has child elements of its own, `on` and `off` for `true` and `false` toggle button states, which appear in the theme definition file as `button.toggle.on` and `button.toggle.off`
- `button` and its child elements define their foreground (`front`) and background (`back`) as separate child elements, so the background of an active toggle button is defined as the child element `button.toggle.on.back`.

The default theme file organizes child elements with nested definitions, but this isn't strictly necessary. You're free to organize your styles how you wish and don't have to nest any of them.

For example, the default theme file is organized from `button` to `button.back` to `button.toggle.on.back`:

```
[button] {
    [button.back] {
        [button.toggle.on.back] {
            ...
        }
        [button.toggle.off.back] {
            ...
        }
    }
}
```

### Defining element properties

Each element might describe the following properties, the nature of which can depend on the element:

- `image`: An image used by the element, such as an icon or background, that's defined as the path to the image. This is typically relative to the `resources/` or `resources/gui` directories.
- `color`: The element's color, defined as a 3- or 4-byte [color hex code](https://www.color-hex.com/). For example, `#FF0000` is a fully opaque red defined as a 3-byte hex code (maximum red, zero green or blue), and is equivalent to the 4-byte hex code `#FF0000FF`. The 4-byte hex code `#FF000080` represents the same red at 50% opacity.
- `font`: The font used for text in the element, defined as the path to the font. This is typically relative to the `resources/` or `resources/gui` directories.
- `size`: A size for some aspect of the element, defined as a number. This can depend on the element and might refer to element size, text size, or something else.
- `sound`: An audio effect associated with the element, defined as the path to the audio file. This is typically relative to the `resources/` or `resources/gui` directories.

Properties might also support different states, designated by a dot (`.`) followed by the state name at the end of the element name. They are assessed in the following order, preempting all other states that follow and might also apply to the element:

- `normal`: A normal, if not default, state for the button. This might not be used in certain contexts, in favor of using the property name without a state (i.e. `color` instead of `color.normal`).
- `disabled`: When the element can't be interacted with.
- `focus`: When the element has focus, such as when you can enter text into a text field, or for the most recently clicked button.
- `hover`: When the mouse pointer is over the element.

### Putting it all together

So to change the background color of a toggle button to red while the mouse cursor is hovered over it and its value is `true`, the theme definition:

- selects `[button.toggle.on.back]`: the **back**ground of the **on** state for the **toggle** **button**
- defines the `color` property with the `hover` state with a hex code for red: `color.hover: #FF0000`

```
[button] {
    [button.toggle.on.back] {
        color.hover: #FF0000
    }
}
```

An example that defines every available property of toggle buttons to color them various shades of green, depending on their state:

```
[button] {
    [button.toggle.on.front] {
        color.normal: #000033
        color.disabled: #333333
        color.focus: #0000A0
        color.hover: #0000A0
    }
    [button.toggle.on.back] {
        color.normal: #0000C0
        color.disabled: #C0C0FF
        color.focus: #0000FF
        color.hover: #0000FF
    }
    [button.toggle.off.front] {
        color.normal: #0000C0
        color.disabled: #A0A0C0
        color.focus: #0000FF
        color.hover: #0000FF
    }
    [button.toggle.off.back] {
        color.normal: #000000
        color.disabled: #333333
        color.focus: #000033
        color.hover: #000033
    }
}
```

### Documenting your theme

You can add comments to your theme by starting a line with a pound/hash sign (`#`). EmptyEpsilon ignores comment lines.

```
[button] {
    # Set active toggle button background to red
    [button.toggle.on.back] {
        color.hover: #FF0000
    }
}
```

## Troubleshooting

- You don't have to quit EmptyEpsilon to test modifications made to a theme definition file. The selected theme is reloaded upon exiting the Options menu.
- Not all elements are themeable.
- Some elements resemble other elements but don't share theme styles. For example, `listbox` options resemble buttons on EmptyEpsilon's default theme, but they're themed entirely separately from `button` elements, including their background images.
- If a themeable element lacks a style definition, it might not be rendered correctly. This behavior can be inconsistent and is a known issue. <!-- https://github.com/daid/EmptyEpsilon/pull/2668 to implement enough theme-level inheritance to fall back on default styles -->
  - Missing element themes are logged in `EmptyEpsilon.log` as warnings. For example, a missing `panel` element style is logged as:

    ```
    [WARNING ]: Can't find panel in theme default. Falling back to 'fallback' style.
    ```

    where `panel` is the element
  - The default font for most themeable elements is defined as the `font` property of the `base` element. Several elements default to the `bold` element's `font` property. Both elements and their `font` properties are required for EmptyEpsilon to load a theme. If no font is defined in the theme or hardcoded into the game for a given element, it should use either the `base` or `bold` font but might also fallback to the first TrueType (`.ttf`) font it locates in the `resources/gui/fonts` directory.
  - The default color for most themeable elements is fully opaque white (`#FFFFFFFF`), which is used if no color is defined in the theme or hardcoded into the game for the element.
  - Entities that use the `size` property might fallback to a value of `12` if not defined.
- Child elements don't automatically inherit properties defined in their parent, although some might be hardcoded to do so. For example, the `button` element has a `size` parameter that applies to all `button. ...` child elements. However, if you want to ensure that the background color of all `button` types and states to the same value, you can't define the color in only the `button` element; you must define that color for each `button. ... .back` child element.
- Fonts with particularly tall or short descenders might be rendered with a baseline that is higher or lower than expected. Use the `font_offset` property in the theme to adjust vertical offset.

## Set a GUI theme

If additional theme definition files exist in the `resources/gui` directory or one of its child directories, a theme selector appears in the Interface Options tab of the Options menu.

You can also set a GUI theme by defining the `guitheme` option in the [[Preferences file]] (`options.ini`).

## Example themes

See the `corners` themes in https://github.com/oznogon/EmptyEpsilon-themes. Themes in the `oz-fork` branch of that repo are designed specifically for this fork.
