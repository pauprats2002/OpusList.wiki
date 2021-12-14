# Funcionality: Test Cases

## Test Case #1
Clone and Build
## Description
Build the project. Clone the github repository to a local folder. Open the project in NetBeans. Clean and Build.
## Expected output
BUILD SUCCESSFUL
## Actual output
BUILD SUCCESSFUL
## Pass
Yes

## Test Case #2
Read
## Description
Load the data from obres.json and show them in the UI.
The JList is a JList<Obra>
## Expected output
The data of every obra is shown in a line of the JList.
## Actual output
The data of every obra is shown in a line of the JList.
## Pass
Yes

## Test Case #3
Insert with image.
## Description
Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. Include an image for the user profile loaded from your local drive. Save the data to the obras.json.
## Expected output
A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
## Actual output
A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
## Pass
Yes

## Test Case #4
Insert without image.
## Description
Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. DO NOT Include an image for the user profile loaded from your local drive: Use the default image. Save the data to the obras.json.
## Expected output
A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
## Actual output
A new record is not added to the obras.json.
## Pass
NO

## Test Case #5
Launch Update dialog with double click.
## Description
In the main view, double click an item.
## Expected output
The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
## Actual output
The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
## Pass
Yes

## Test Case #6
Launch Update dialog from menu and search an item.
Description
Launch Update dialog. Insert a valid registre number in the search TextField.
## Expected output
The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
## Actual output
The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.
## Pass
Yes

## Test Case #7
Launch Update dialog from menu and search an item.
## Description
Launch Update dialog. Insert an invalid or non-existing registre number in the search TextField.
## Expected output
An info message appears.
## Actual output
An info message appears.
## Pass
Yes

## Test Case #8
Test Update.
## Description
From the Update dialog with valid data, modify any info. Click Update. Click Save.
## Expected output
The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.
## Actual output
The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.
## Pass
Yes

## Test Case #9
Test Delete.
## Description
Open the delete dialog. Select an Obra from the ComboBox. 
## Expected output
A ComboBox<Obra> shows all the obras. 
## Actual output
A ComboBox<Obra> shows all the obras. 
## Pass
Yes

## Test Case #10
Test Delete button.
## Description
With a selected Obra, press Delete. Press Save.
## Expected output
When delete is pressed the Delete dialog closes and returns to the main view. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. If the obra has an associated profile image, the .jpg file is deleted.
## Actual output
When delete is pressed the Delete dialog closes and returns to the main view. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. If the obra has an associated profile image, the .jpg file is deleted.
## Pass
Yes

## Test Case #11
Update a work of art and leave it without an image
## Description
In the update dialog, update an Image, update it removing the image.
## Expected output
When the update is pressed the Update Dialog should send an error that the image does not exist or it should put a default image.
## Actual output
The project saves the artwork without an image.
## Pass
NO

## Test Case #12
Update an artwork without image.
## Description
In the update dialog, the program returns the fields and gives you a default image in the image field.
## Expected output
When you open an artwork without Image, returns a default Image in the image field.
## Actual output
When you open it, it gives you an error and returns blank fields.
## Pass
NO

# Naming
The developer chooses clear names for variables, classes, methods, etc.
Naming conventions of visual components.

8

# Don’t Repeat Yourself (DRY)
Búsqueda de patrones de código repetido que se puedan simplificar en un método.

8