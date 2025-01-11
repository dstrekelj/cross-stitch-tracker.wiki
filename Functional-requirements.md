Welcome to the cross-stitch-tracker wiki!

## Glossary

_Chart_ &mdash; The foundational grid or framework on which the design (Pattern) is placed. It represents the canvas where each square corresponds to a potential Stitch location.

_Pattern_ &mdash; The specific design or artwork applied to the Chart. It details the visual elements, including colours and stitch types, that will fill the Chart's grid.

_Stitch_ &mdash; The basic unit of sewing or embroidery. It refers to the individual loop or pass of thread through fabric or other material. Stitches are aligned in a grid Pattern, with each Stitch covering one square of the grid.

_System_ &mdash; The complete cross-stitch tracker application, encompassing all components that work together to provide users with the functionality to create and manage cross-stitch projects.

_User_ &mdash; An individual who interacts with the cross-stitch tracker application to create, manage, and track cross-stitch projects.

## Features and scenarios

### Fx - Application shell

#### FxSx - ...

### Fx - Chart management

#### FxSx - The User creates a new Chart

##### ⏹️ Preconditions

- N/A

##### 🔫 Trigger event

The User requests the System to create a new Chart using the System's UI.

##### ✅ Main success scenario

```
1. The System checks if a new Chart can be created
1a. It confirms a Chart is not already active
2. The System displays a UI prompting the User to input Chart properties:
2a. Name
2b. Author
2c. Width (number of stitches)
2d. Height (number of stitches)
3. The User completes the prompt:
3a. It inputs valid data
3b. It confirms the request to create a new Chart
4. The System validates the input data:
4a. Name contains valid characters, and its length is within allowable limits
4b. Author contains valid characters, and its length is within allowable limits
4c. Width is an integer within allowable limits
4d. Height is an integer within allowable limits
5. The System proceeds to create a new Chart:
5a. It displays a square grid that has Height number of rows and Width number of columns
5b. It displays an indicator highlighting the centre row and column
5c. It displays an indicator highlighting every 10th row and column
5d. It displays the Chart properties
5d1. Name
5d2. Author
5d3. Width
5d4. Height
6. The System hides the prompt UI
7. The System alerts the user the Chart was created successfully
```

##### 💣 Extension 1a1. The System has an active Chart

```
a. The System confirms a Chart is already active
b. The System displays a UI informing the User that unsaved changes will be lost and requests confirmation for creating a new Chart
c. The User confirms the request
d. The System hides the confirmation UI
e. Main success scenario continues from step 2
```

##### 💣 Extension 1a1c. The User cancels the request to confirm creating a new Chart

```
1. The User cancels the request to confirm creating a new Chart
2. The System hides the confirmation UI
3. Main success scenario terminates
```

##### 💣 Extension 3b1. The User cancels the request to create a new Chart

```
a. The User cancels the request to create a new Chart
b. The System hides the prompt UI
c. Main success scenario terminates
```

##### 💣 Extension 4a1. Name contains invalid characters or its length is not within allowed limits

```
a. The System determines Name to contain invalid characters or its length not to be within allowed limits
b. The System informs the User of the error
c. Main success scenario continues from step 3a
```

##### 💣 Extension 4b1. Author contains invalid characters or its length is not within allowed limits

```
a. The System determines Name to contain invalid characters or its length not to be within allowed limits
b. The System informs the User of the error
c. Main success scenario continues from step 3a
```

##### 💣 Extension 4c1. Width is not an integer or within allowed limits

```
a. The System determines Width is not an integer or within allowed limits
b. The System informs the User of the error
c. Main success scenario continues from step 3a
```

##### 💣 Extension 4d1. Height is not an integer or within allowed limits

```
a. The System determines Height is not an integer or within allowed limits
b. The System informs the User of the error
c. Main success scenario continues from step 3a
```

#### FxSx - The User modifies the active Chart's Name

##### ⏹️ Preconditions

- The System has an active Chart

##### 🔫 Trigger event

The User requests the System to modify the active Chart using the System's UI.

##### ✅ Main success scenario

```
1. ...
```

##### 💣 Extension ...

```
...
```

#### FxSx - The User modifies the active Chart's Author

##### ⏹️ Preconditions

- The System has an active Chart

##### 🔫 Trigger event

The User requests the System to modify the active Chart using the System's UI.

##### ✅ Main success scenario

```
1. ...
```

##### 💣 Extension ...

```
...
```

#### FxSx - The User modifies the active Chart's Width

##### ⏹️ Preconditions

- The System has an active Chart

##### 🔫 Trigger event

The User requests the System to modify the active Chart using the System's UI.

##### ✅ Main success scenario

```
1. ...
```

##### 💣 Extension ...

```
...
```

#### FxSx - The User modifies the active Chart's Height

##### ⏹️ Preconditions

- The System has an active Chart

##### 🔫 Trigger event

The User requests the System to modify the active Chart using the System's UI.

##### ✅ Main success scenario

```
1. ...
```

##### 💣 Extension ...

```
...
```

#### FxSx - The User saves the active Chart

##### ⏹️ Preconditions

- The System has an active Chart

##### 🔫 Trigger event

The User requests the System to save the active Chart using the System's UI.

##### ✅ Main success scenario

```
1. ...
```

##### 💣 Extension ...

```
...
```

#### FxSx - The user loads a Chart

##### ⏹️ Preconditions

- ...

##### 🔫 Trigger event

The User requests the System to load a Chart using the System's UI.

##### ✅ Main success scenario

```
1. ...
```

##### 💣 Extension ...

```
...
```

### F1 - Pattern creation

As a user, I want to create a new pattern with specific dimensions, so that I can start a personalized project.

#### F1S1 - The user creates a new Pattern

##### Main success scenario

```
1. The user requests the system to create a new Pattern
2. The system displays a UI that prompts the user to input:
2a. The Pattern name
2b. The Pattern width (number of stitches)
2c. The Pattern height (number of stitches)
3. The user inputs valid data
4. The user confirms the request by completing the prompt
5. The system validates the input data:
5a. The Pattern name contains valid characters, and its length is within allowable limits
5b. The Pattern width is within allowable limits
5c. The Pattern height is within allowable limits
6. The system proceeds to create a new Pattern:
6a. Create an empty Pattern of the given width and height
6b. Display the empty Pattern on the UI to make it the active pattern
6b. Display the Pattern name on the UI to indicate it as the active Pattern
6d. Inform the user that the Pattern was created successfully

```

##### Extension 1a: The user has unsaved work on the active Pattern

```
1. The system informs the user that unsaved work on the active Pattern will be lost, and prompts the user to confirm the request
2. The user confirms the request by completing the prompt
3. Main success scenario continues from step 2
```

##### Extension 5a: The system determines one or more input data to be invalid

```
1. The system informs the user of the invalid data, why it is invalid, and how to correct it
2. Main success scenario continues from step 3
```

##### Extension 6a: The system fails to create a new Pattern

```
1. The system alerts the user of the error that occurred and caused it to fail to create a new Pattern
2. Main success scenario terminates
```

#### F1S2 - The user opens an existing Pattern

##### Main success scenario

```
1. The user requests the system to open an existing Pattern
2. The system displays a UI that prompts the user to:
2a. Select a Pattern from a list of Patterns stored in the system
2b. Submit the request to open the selected Pattern
3. The user completes the prompt
4. The system displays the selected Pattern on the UI
```

#### F1S3 - The user adds a Stitch to the Pattern

##### Main success scenario

```
1. The user requests the system to add a Stitch to the Pattern providing the information:
1a. The position of the Stitch on the pattern
1b. The Stitch type (one of): cross-stitch, half-stitch, quarter-stitch, three-quarter stitch
1c. The Stitch unique symbol
2. The system stores the Stitch on the Pattern
3. The system displays the Stitch on the Pattern on the UI
```

#### F1S4 - The user changes a Stitch on the Pattern

##### Main success scenario

```
1. The user requests the system to change a Stitch on the Pattern providing the information:
1a. The position of the Stitch on the pattern
1b. The Stitch type (one of): cross-stitch, half-stitch, quarter-stitch, three-quarter stitch
1c. The Stitch unique symbol
2. The system updates the Stitch on the Pattern
3. The system displays the Stitch on the Pattern on the UI
```

#### F1S5 - The user removes a Stitch from the Pattern

```
1. The user requests the system to remove a Stitch on the Pattern providing the information:
1a. The position of the Stitch on the pattern
2. The system removes the Stitch on the Pattern
3. The system displays the Pattern on the UI without the Stitch
```

### F2 - Pattern management

As a user, I want to manage my Patterns, so that I can organise my cross-stitch projects.

#### F2S1 - The user exports a Pattern to a standardised file format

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

#### F2S2 - The user imports a Pattern from a standardised file format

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

### F3 - Creating patterns from images

As a user, I want to convert an image into a Pattern, so that I can save time drawing a pattern for the image by hand.

#### F3S1 - The user creates a Pattern from an image in the clipboard

##### Main success scenario

```
1.
```

#### F3S2 - The user creates a Pattern from an image at a URL

##### Main success scenario

```
1.
```

#### F3S3 - The user creates a Pattern from an image on the device

##### Main success scenario

```
1.
```

### F4 - Embroidery thread inventory management

As a user, I want to manage the embroidery thread in my inventory, so that I can keep stock and replenish embroidery threads ahead of new projects.

#### F4S1 - The user adds embroidery thread to the inventory

##### Main success scenario

```
1.
```

#### F4S2 - The user changes embroidery thread in the inventory

##### Main success scenario

```
1.
```

#### F4S3 - The user removes embroidery thread from the inventory

##### Main success scenario

```
1.
```

### F5 - Colour chart management

As a user, I want to map the colour values of image pixels to embroidery thread colours, so that I can more accurately represent the original image's colours in the cross-stitch.

#### F5S1 - The user adds a colour mapping to the colour chart

##### Main success scenario

```
1.
```

#### F5S2 - The user changes a colour mapping in the colour chart

##### Main success scenario

```
1.
```

#### F5S3 - The user removes a colour mapping from the colour chart

##### Main success scenario

```
1.
```

#### F5S4 - The user exports the colour chart to a standardised file format.

##### Main success scenario

```
1.
```

#### F5S5 - The user imports the colour chart from a standardised file format.

##### Main success scenario

```
1.
```

### F6 - Progress tracking

As a user, I want to mark the stitches I made on my cross-stitch project, so that I can keep track of my progress.

#### F6S1 - The user marks a stitch as stitched

##### Main success scenario

```
1. The user requests a specific Stitch on the Pattern to be marked as stitched
2. The system validates the Stitch can be marked as stitched:
2a. The Stitch exists on the Pattern
2b. The Stitch is not already marked as stitched
3. The system proceeds to:
3a. Update the status of the Stitch to stitched
3b. Display the Stitch as stitched to visually differentiate it from the unstitched Stitches
```

##### Extension 2a: The system determines the Stitch cannot be marked as stitched

```
1. The system alerts the user that an invalid Stitch was requested to be marked as stitched
2. Main success scenario continues from step 1
```

##### Extension 3a: The system fails to mark the Stitch as stitched

```
1. The system alerts the user of the error that occurred and caused it to fail to mark the Stitch as stitched
2. Main success scenario terminates
```

#### F6S2 - The user marks a stitch as unstitched

##### Main success scenario

```
1. The user requests a specific Stitch on the Pattern to be marked as unstitched
2. The system validates the Stitch can be marked as unstitched:
2a. The Stitch exists on the Pattern
2b. The Stitch is not already marked as unstitched
3. The system proceeds to:
3a. Update the status of the Stitch to unstitched
3b. Display the Stitch as unstitched to visually differentiate it from the stitched Stitches
```

##### Extension 2a: The system determines the Stitch cannot be marked as unstitched

```
1. The system alerts the user that an invalid Stitch was requested to be marked as unstitched
2. Main success scenario continues from step 1
```

##### Extension 3a: The system fails to mark the Stitch as unstitched

```
1. The system alerts the user of the error that occurred and caused it to fail to mark the Stitch as unstitched
2. Main success scenario terminates
```
