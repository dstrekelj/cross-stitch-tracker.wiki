Welcome to the cross-stitch-tracker wiki!

## Glossary

_Pattern_ &mdash; A cross-stitch pattern is a rectangular canvas made up of zero or more stitches laid out on a square grid.

_Stitch_ &mdash; A stitch is the basic unit of sewing or embroidery. It refers to the individual loop or pass of thread through fabric or other material.

## Features

### U1 - The user can create a new Pattern

As a user, I want to create a Pattern, so that I can design my cross-stitch project.

#### U1F1 - The user creates a new Pattern

##### Main success scenario

```
1. The user requests the system to create a new Pattern
2. The system displays a UI that prompts the user to:
2a. Enter the Pattern name
2b. Enter the Pattern width
2c. Enter the Pattern height
2c. Submit the request to create the Pattern
3. The user completes the prompt
4. The system determines the entered information to be correct:
4a. The Pattern name contains a number of valid characters that is within the bounds of the minimum and maximum
4b. The Pattern width is within the bounds of a minimum and maximum value
4c. The Pattern height is within the bounds of a minimum and maximum value
5. The system displays the newly created Pattern on the UI
```

##### Extension 1a: The user has unsaved work on the active Pattern

```
1. The system informs the user that unsaved work on the active Pattern will be lost, and prompts the user to confirm the request
2. The user confirms the request
3. Main success scenario continues from step 2
```

##### Extension 4a1: The Pattern name is invalid

```
a. The system determines that the Pattern name contains disallowed characters or is outside of the bounds of a minimum and maximum length
b. The system alerts the user to fix the provided information
c. Main success scenario continues from step 2a
```

##### Extension 4b1: The Pattern width is invalid

```
a. The system determines that the Pattern width is not within the bounds of a minimum and maximum value
b. The system alerts the user to fix the provided information
c. Main success scenario continues from step 2b
```

##### Extension 4c2: The Pattern height is invalid

```
a. The system determines that the Pattern width is not within the bounds of a minimum and maximum value
b. The system alerts the user to fix the provided information
c. Main success scenario continues from step 2c
```

#### U1F2 - The user opens an existing Pattern

##### Main success scenario

```
1. The user requests the system to open an existing Pattern
2. The system displays a UI that prompts the user to:
2a. Select a Pattern from a list of Patterns stored in the system
2b. Submit the request to open the selected Pattern
3. The user completes the prompt
4. The system displays the selected Pattern on the UI
```

#### U1F3 - The user adds a Stitch to the Pattern

##### Main success scenario

```
1. The user requests the system to add a Stitch to the Pattern providing the information:
1a. The position of the Stitch on the pattern
1b. The Stitch type (one of): cross-stitch, half-stitch, quarter-stitch, three-quarter stitch
1c. The Stitch unique symbol
2. The system stores the Stitch on the Pattern
3. The system displays the Stitch on the Pattern on the UI
```

#### U1F4 - The user changes a Stitch on the Pattern

##### Main success scenario

```
1. The user requests the system to change a Stitch on the Pattern providing the information:
1a. The position of the Stitch on the pattern
1b. The Stitch type (one of): cross-stitch, half-stitch, quarter-stitch, three-quarter stitch
1c. The Stitch unique symbol
2. The system updates the Stitch on the Pattern
3. The system displays the Stitch on the Pattern on the UI
```

#### U1F5 - The user removes a Stitch from the Pattern

```
1. The user requests the system to remove a Stitch on the Pattern providing the information:
1a. The position of the Stitch on the pattern
2. The system removes the Stitch on the Pattern
3. The system displays the Pattern on the UI without the Stitch
```

### U2 - Pattern management

As a user, I want to manage my Patterns, so that I can organise my cross-stitch projects.

#### U2F1 - The user exports a Pattern to a standardised file format

##### Main success scenario

```
1.
```

#### U2F2 - The user imports a Pattern from a standardised file format

##### Main success scenario


```
1.
```

### U3 - Image-to-pattern conversion

As a user, I want to convert an image into a pattern, so that I can save time drawing a pattern for the image by hand.

#### U3F1 - The user creates a Pattern from an image in the clipboard

##### Main success scenario

```
1.
```

#### U3F2 - The user creates a Pattern from an image at a URL

##### Main success scenario

```
1.
```

#### U3F3 - The user creates a Pattern from an image on the device

##### Main success scenario

```
1.
```

### Embroidery thread management

As a user, I want to manage the embroidery thread in my inventory, so that I can keep stock and replenish embroidery threads ahead of new projects.

#### Acceptance criteria

An embroidery thread can be created with the manufacturer's colour code and length.

An embroidery thread can be edited.

An embroidery thread can be removed.

### Colour chart management

As a user,
I want to map the colour values of image pixels to embroidery thread colours,
so that I can more accurately represent the original image's colours in the cross-stitch.

#### Acceptance criteria

A colour chart can be created with a name and a list of zero or more colour-mappings. A colour-mapping links a computer colour value to an embroidery thread manufacturer's colour code.

A colour chart can be stored.

A colour chart can be edited.

A colour chart can be removed.

A colour chart can be exported to a standardised file format.

A colour chart can be imported from a standardised file format.