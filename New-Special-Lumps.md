## Fonts

Used to define fonts with a bit more control over what letter represents what. The definitions look like:

```cs
font <NAME>
{
    align = <BOTTOM or CENTER or TOP>;  // Optional
    grayscale = <BOOLEAN>;  // Optional
    space = <INTEGER>;  // Optional
    characters
    {
        <CHARACTER_STRING> <IMAGE> [default] [align <BOTTOM or CENTER or TOP>];
        // ... repeated for each character
    }
}
```

- **align**: Tells it which vertical component to align to. This is either `bottom`, `center`, or `top`. Bottom means it will draw from the bottom up. Top means it will draw from the top down. Center means it will align it at the center with respect to the center of the image. Note that these are all relative to the max character height, so a font that has a height of 12 and draws from either top/bottom will have a 2 pixel padding at the opposite end. For `center`, this doesn't matter since it will align the center of the character image to the center of the tallest character. By default, this is `bottom`.

- **grayscale**: When generating the image, it will convert it to a grayscale image so it can be colorized by shaders.

- **space**: The space character is not usually a part of the fonts, so we can optionally customize what its width would be by this value.

- **characters**: The definition of all the characters. This should not be empty. Each character needs a definition. There are optional parameters you can put after it. One is `default` (must come first) which says any unknown characters are mapped onto this character. It is an error to provide this twice or to omit it (meaning no character has the `default` label). Custom alignment can be done by writing `align <TYPE>` as well, which will bypass the default alignment of the font.

An example of a font:

```cs
font RandomFont
{
    space = 7;
    grayscale = true;
    characters 
    {
        "-" FNTMINUS align center;
        "%" FNTPRCNT;
        "0" FNTNUM0 default;
        "1" FNTNUM1;
        "2" FNTNUM2;
        "3" FNTNUM3;
        "4" FNTNUM4;
    }
}
```