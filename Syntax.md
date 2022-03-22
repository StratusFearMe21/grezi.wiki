The grezi syntax is made up of 3 components
- Viewboxes
- Objects
- Slides

These 3 concepts combine together to make up a very cool looking and lively slideshow

# Viewboxes

Viewboxes allow grezi to compute the alignment of objects on screen automatically, they describe the method in which you want to split a large area, into multiple smaller areas, in which objects and other viewboxes can go, using constraints. This is how to make one
```
HalfAndHalf: Size[0] ^
    1:2,
    1:2,
];
```
The first bit of syntax, `HalfAndHalf`, is the name of the Viewbox. We can use this name to reference it in other viewboxes, or later in our slides.

Next is the area in which the viewbox is split. You can either have viewboxes inside of viewboxes by referencing another viewbox's name, or you can split the full screen using the viewbox by specifying `Size` instead.

Next to this name, we have the sub-box that we want our viewbox to split on. For example, in the example above, these would be our sub boxes
```
 --------------
|              |
|       0      |
 --------------
 --------------
|              |
|       1      |
 --------------
```
`Size` always has one sub box on index `0`

After this index, we have the direction that we want our viewbox to split. `^` or `_` splits our viewboxes vertically, while `>` or `<` split our viewbox horizontally. For sub boxes, horizontal splitting increases the sub box's index to the right, and down for vertical splitting.

Now, we have a list of constraints. These tell grezi how we want our box to be split. there are multiple different constraints you can use

- `50%` > Percentages
- `1:2` > Ratios
- `960+` > Maximum length
- `960-` > Minimum length
- `960` > Fixed length

All the constraints are separated by commas.

Finally, we end our viewbox with a right square bracket and a semicolon.

## Examples

Here are some example viewboxes, and the layouts they would produce
```
TwoAndOneThird: Size[0] >
    1:3,
    2:3,
];
```
```
 ---  ------
| 0 ||  1   |
|   ||      |
 ---  ------
```
```
TwoAndOneThird: Size[0] >
    1:3,
    2:3,
];

HalfInside: TwoAndOneThird[1] ^
    1:2,
    1:2,
];
```
```
 ---  ------
|   ||   0  |
| 0 ||------| <- 1
|   ||   1  |
 ---  ------
```

# Objects

Objects decide how grezi moves text and images between slides. You can create one like this

```
Title: Header(
    value: "Grezi!",
);
```

First we have the name of the object, then we have the object's type, then we have the keys and values of the object, encapsulated in parentheses and separated by commas. There are currently 3 types of objects so far

- Headers (`Header`)
- Paragraphs (`Paragraph`)
- Images (`Image`)

Headers and paragraphs must have a `value` while images must have a `path`. Headers and paragraphs can also have `font_size` and `font_family`.

# Slides

Slides decide the path of which objects move one screen and also which objects are on screen. This is a slide

```
{
    Title: HalfAndHalf[0]^^..,
}[];
```
Slide are lists of objects and their movement paths, separated by commas and delimited by curly brackets. An item in this list contains the name of an object, the name of a viewbox, a sub box inside that viewbox, and a path to travel between viewbox's,

a path is made up of 4 charecters which describe the sides of a viewbox, here are some examples

- `....` > Center center to center center
- `^<^>` > Top left to top right
- `__..` > Bottom center to center center
- `^^..` > Top center to center center

The first 2 characters describe a position on the viewbox the object was last, and the last 2 characters describe a position of the viewbox that the object is going. Line up strings can omitted if the object is already on screen.
```
{
    Title: HalfAndHalf[0]^^..,
}[];

{
    Title: HalfAndHalf[1],
}[];
```
Slides can also contain audio by adding the `Play()` function inside the brackets
```
{
    Title: HalfAndHalf[1],
}[
    Play("sound.ogg"),
];
```
Audio is still in beta though so it might be slower on certain systems.