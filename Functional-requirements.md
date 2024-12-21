Welcome to the cross-stitch-tracker wiki!

## Glossary

_Pattern_ &mdash; A cross-stitch pattern is a rectangular canvas made up of zero or more stitches laid out on a square grid.

_Stitch_ &mdash; A stitch is the basic unit of sewing or embroidery. It refers to the individual loop or pass of thread through fabric or other material.

## Features

### U1 - The user can create a new Pattern

As a user, I want to create a Pattern, so that I can design my cross-stitch project.

#### U1S1 - The user creates a new Pattern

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

#### U1S2 - The user opens an existing Pattern

##### Main success scenario

```
1. The user requests the system to open an existing Pattern
2. The system displays a UI that prompts the user to:
2a. Select a Pattern from a list of Patterns stored in the system
2b. Submit the request to open the selected Pattern
3. The user completes the prompt
4. The system displays the selected Pattern on the UI
```

#### U1S3 - The user adds a Stitch to the Pattern

##### Main success scenario

```
1. The user requests the system to add a Stitch to the Pattern providing the information:
1a. The position of the Stitch on the pattern
1b. The Stitch type (one of): cross-stitch, half-stitch, quarter-stitch, three-quarter stitch
1c. The Stitch unique symbol
2. The system stores the Stitch on the Pattern
3. The system displays the Stitch on the Pattern on the UI
```

#### U1S4 - The user changes a Stitch on the Pattern

##### Main success scenario

```
1. The user requests the system to change a Stitch on the Pattern providing the information:
1a. The position of the Stitch on the pattern
1b. The Stitch type (one of): cross-stitch, half-stitch, quarter-stitch, three-quarter stitch
1c. The Stitch unique symbol
2. The system updates the Stitch on the Pattern
3. The system displays the Stitch on the Pattern on the UI
```

#### U1S5 - The user removes a Stitch from the Pattern

```
1. The user requests the system to remove a Stitch on the Pattern providing the information:
1a. The position of the Stitch on the pattern
2. The system removes the Stitch on the Pattern
3. The system displays the Pattern on the UI without the Stitch
```

### U2 - The user can manage Patterns

As a user, I want to manage my Patterns, so that I can organise my cross-stitch projects.

#### U2S1 - The user exports a Pattern to a standardised file format

##### Main success scenario

```
1. The user requests the system to export the Pattern to a standardised file format
2. The system serialises the Pattern and all information related to it in its current state to a standardised file format
3. The system displays a UI that prompts the user to:
3a. Choose the location of the exported file on the user's device file system
3b. Enter the name of the exported file
4. The user completes the prompt
5. The system saves the exported file to the chosen location on the user's device file system using the entered file name
6. The system alerts the user that the export was successful
```

#### U2S2 - The user imports a Pattern from a standardised file format

##### Main success scenario

```
1. The user requests the system to import the Pattern from a standardised file format
2. The system displays a UI that prompts the user to:
2a. Choose the location of the file to import from on the user's device file system
3. The user completes the prompt
4. The system deserialises the imported file format into a Pattern and all information related to it
5. The system displays the Pattern on the UI
6. The system alerts the user that the import was successful
```

### U3 - The user can create a Pattern from an image

As a user, I want to convert an image into a pattern, so that I can save time drawing a pattern for the image by hand.

#### U3S1 - The user creates a Pattern from an image in the clipboard

##### Main success scenario

```
1.
```

#### U3S2 - The user creates a Pattern from an image at a URL

##### Main success scenario

```
1.
```

#### U3S3 - The user creates a Pattern from an image on the device

##### Main success scenario

```
1.
```

### U4 - The user can manage an inventory of embroidery threads

As a user, I want to manage the embroidery thread in my inventory, so that I can keep stock and replenish embroidery threads ahead of new projects.

#### U4S1 - The user adds embroidery thread to the inventory

##### Main success scenario

```
1.
```

#### U4S2 - The user changes embroidery thread in the inventory

##### Main success scenario

```
1.
```

#### U4S3 - The user removes embroidery thread from the inventory

##### Main success scenario

```
1.
```

### U5 - The user can manage a colour chart

As a user, I want to map the colour values of image pixels to embroidery thread colours, so that I can more accurately represent the original image's colours in the cross-stitch.

#### U5S1 - The user adds a colour mapping to the colour chart

##### Main success scenario

```
1.
```

#### U5S2 - The user changes a colour mapping in the colour chart

##### Main success scenario

```
1.
```

#### U5S3 - The user removes a colour mapping from the colour chart

##### Main success scenario

```
1.
```

#### U5S4 - The user exports the colour chart to a standardised file format.

##### Main success scenario

```
1.
```

#### U5S5 - The user imports the colour chart from a standardised file format.

##### Main success scenario

```
1.
```