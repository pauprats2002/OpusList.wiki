# Functionality: Test Cases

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
The project won't let me insert
## Pass
NO

## Test Case #4
Insert without image.
## Description
Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. DO NOT Include an image for the user profile loaded from your local drive: Use the default image. Save the data to the obras.json.
## Expected output
A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.
## Actual output
A new record is added to the obras.json with a default Image.
## Pass
Yes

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
## Description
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



