# The `ansi_colors` Submodule

This module is designed to prettify the printing of strings to the terminal using [ANSI escape codes](https://en.wikipedia.org/wiki/ANSI_escape_code). Lets start by looking at what is made of.

**_Note_**: not all the ANSI codes in existence and that you'll find in the provided link were used since a lot do not work in all terminals.

## AnsiFontColors

The first thing we are gonna look is the class `AnsiFontColors`. As the name suggest it provides utilities for coloring the output to the terminal.

This class is manly made of constant attributes, each representing a specific color or background color, read the name to know which one. As you can guess from the previous statement is it possible to color both the foreground, so the individual letters, and also the background of them.

As said before this class as a couple of constants representing colors, except for two of them:

- `INVERT`
- `CLEAR`

Their names are pretty straightforward but, just to be sure, the first one flips foreground and background, so if your terminal is all *hacky* with a black background and green foreground, you'll now have a green background with words in black. The second one is probably even more straightforward, it basically clears the terminal, it can be seen as executing the `clear` command in unix-like sysem, aka Linux and Mac, or the `cls` in the Windows Command Prompt (btw I would suggest you to change and use Powershell, where the command is also `clear`, and is way more modern).

This class provides other two functions that are:

- `eight_bit_color(...)`
- `twenty_four_bit_color(...)`

Which are very clearly explained in their respective documentation.

## AnsiFontDecorations and AnsiFontWeights

This two [enumerations](https://en.wikipedia.org/wiki/Enumerated_type) provides additional codes respectively for decorating the font and adding/removing weight to it. For more informations just look at the constants names.

## Resetting

After you have applied all your awesome ANSI code to prettify the string that will be printed you mustn't forget to reset, because otherwise that particular configuration will also be applied to all the string you'll print afterwards, <ins>even after exiting your program</ins>, if you reuse the same terminal.

For this purpose the module provides the `RESET` constants that will do exactly what the name implies: resetting all the customization provided by previously inserted ANSI codes.

**_Note_**: this constants isn't inside any class, it's global in the submodule.

## Usage

Here are provided some usage examples. First of all, lets see how a standard print is in my terminal:

```python
print("Hello, World!")
```

![ansi_colors_01](https://github.com/AlessandroMuscio/kibo_pgar_lib/assets/56693783/8a1dc9c3-1334-46ea-a668-408a90f17eab)

As you can you can see my terminal has a dark blue background with a white foreground, lets try inverting it.

```python
print(f"{kibo.AnsiFontColors.INVERT}Hello, World!{kibo.RESET}")
```

![ansi_colors_02](https://github.com/AlessandroMuscio/kibo_pgar_lib/assets/56693783/53837aba-7421-4618-827f-b2992b237796)

Now I have a white background with a dark blue foreground :)

Of course, the codes can be combined. Lets imagine we need to display an error message, we would want it to stand out for the user, we can start by making it red.

```python
print(f"{kibo.AnsiFontColors.RED}Error!{kibo.RESET}")
```

![ansi_colors_03](https://github.com/AlessandroMuscio/kibo_pgar_lib/assets/56693783/4fed1e57-3493-4a05-8c3e-4a0c34bbeb2d)

Definitely standing out, but I think we can upgrade it.

```python
print(f"{kibo.AnsiFontColors.RED}{kibo.AnsiFontWeights.BOLD}{kibo.AnsiFontDecorations.UNDERLINE}Error!{kibo.RESET}")
```

![ansi_colors_04](https://github.com/AlessandroMuscio/kibo_pgar_lib/assets/56693783/0b7d23ef-df2b-4701-b86b-14d4e5d780ae)

Much better I'd say :)