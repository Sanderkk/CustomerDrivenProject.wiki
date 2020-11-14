# User Guide
## Log in to the System
A. Log in by clicking the “Sign In” button shown in  Figure 1 and filling in your credentials. You need to be granted access to log into the system. If you do not have access, contact your IT administrator.

B. If you have Two Factor Authentication (2FA) set up on your Microsoft account, you will be prompted to a screen like in Figure 2. You may click the button “Next” or “Neste” and proceed with the instruction on the screen for signing in.


![Sign in](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/sign_in.PNG)
Figure 1
![2FA](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/login_2fa.PNG)
Figure 2

## Researcher
### 1. Add a New Dashboard

A. Navigate to the dashboards tab by clicking “Dashboards” in the navigation bar,  marked as 1 and with orange outline in Figure 3.

B. Click the “Create Dashboard” button 2a for creating a new dashboard. When your dashboards page is empty, button 2b is visible and has the same functionality as 2a. Both 2a and 2b are marked with a green outline.

C. You will be prompted to a new screen, as shown in Figure 4, which is the screen for creating a new dashboard. The dashboard title and description can be changed by editing the text fields marked with 3 and 4, and changes can be saved by clicking on the “Save” button marked with 6 and a purple outline.

D. A new dashboard is created and can be viewed by navigating to the dashboard tab in the navigation bar, as described in step A above.

![Add a new dashboard 1](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/dashboard_empty.PNG)
Figure 3

![Add a new dashboard 2](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/dashboard_add_new.PNG)
Figure 4

### 2. Add a New Cell to a Dashboard

A. To add a cell to a given dashboard, navigate to the dashboard tab as described in step A of “2. Add a new Dashboard” section and select a dashboard by clicking on it.

B. Click on the “Add Cell” button marked as 7 with red outline, shown in Figure 4, to create a new cell. 

C. To add a sensor to the cell, select a sensor type and sensor number in the checkboxes shown in Figure  5. This is marked as 1 with green outline and 2 with orange outline in Figure 5. 

D. (optional) Repeat step C for each sensor you want to add to the cell.

E. Thereafter, click the object marked as 3 with a red outline in Figure 5 to show the calendar pop-up, shown in Figure 6. Select the wanted time interval by clicking the start and end date.

F. Graph options can be added to the cell by filling the form marked as 4 with purple outline in Figure 5. 

G. Metadata for the sensors in the cell can be viewed by clicking the “View Metadata” button marked as 5 with pink outline in Figure 5. A new popup screen appears, as shown in Figure 7.

H. To add the cell to the dashboard, press the “Save Cell” button marked as 6 with red outline in Figure 5.

![Add Cell](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/cell_edit_double_filled.PNG)
Figure 5

![Date widget](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/cell_dato_object.PNG)
Figure 6

![Metadata new cell](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/dashboard_created_metadata.PNG)
Figure 7

### 3. Cell Operations

A. Navigate to the dashboard tab as described in step A of “2. Add a new Dashboard” section. Enter the dashboard for which you want to perform cell operations. 

B. Hover over the “cog” icon on the top right of the desidered cell. This will show three options, as shown in Figure 8.
 
C. To edit a cell, press the “Edit graph” button marked as 2 with green outline in Figure 8. Clicking the button redirects you to the same screen as shown in Figure 5. You can thereafter modify the cell. The changes are saved when you click the “Save Cell” button, marked as 6 with red outline in Figure 5.
 
D. To view the sensor's metadata for that cell, click the “Metadata” button marked as 3 with red outline in Figure 8. A pop-up with metadata appears, as shown in Figure 9.

E. To delete a cell, click the “Delete” button marked as 4 with orange outline, shown in Figure 8.

![Created Dashboard Options](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/dashboard_created_options.png)
Figure 8

![Created Dashboard Metadata](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/dashboard_created_metadata.PNG)
Figure 9

## Engineer

### 1. Edit Metadata of a Sensor
A. Navigate to the admin page by clicking “Admin Page” in the navigation bar.

B. Navigate to the metadata tab by clicking the “Metadata” tab marked as 1 with brown outline in Figure 10.

C. Type the sensor number in the textbox ,marked as 2 with a green outline in  Figure 10, and click the adjacent “Search” button. Autocomplete will assist you in finding the right sensor.

D. A form, like the one marked 3 with blue outline in Figure 10, containing metadata for that sensor will appear. Select and edit some of the fields. The calendar pop-up, shown in Figure 6, will appear when editing dates.

E. Click the “Save” button, marked as 4 with orange outline in Figure 10, to update the metadata for that sensor.

![Edit Metadata](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/admin_edit_metadata.PNG)
Figure 10

### 2. Add a New Sensor to the System

A. Navigate to the metadata tab by following steps A and B of the “5. Edit Metadata of a Sensor” section.

B. Write the number of the new sensor in the search field, marked as 1 with dark blue outline in Figure 11. When clicking the adjacent “Search” button, and the sensor number is not registered in the database, the card shown in Figure 11 appears. If you want to add a new sensor, click the button “Yes”, marked as 2 with purple outline.This will make an empty form appear, marked as 5 with red outline in Figure 12.

C. Fill out the form with metadata for the new sensor. The required fields are marked with a red star.

D. Save the new sensor by clicking the button “Save” marked as 6 with orange outline in Figure 12.

![Add Metadata 1](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/admin_new_metadata.PNG)
Figure 11

![Add metadata 2](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/admin_edit_new_metadata_updated.png)
Figure 12

### 3. Upload Sensor Data to Existing Sensors

A. Navigate to the admin page by clicking “Admin Page” in the navigation bar. A screen as shown in Figure 13 will appear.

B. Make sure you are on the “Upload data” tab. If not, press on the “Upload data” tab marked as 1 with a green outline in Figure 13. 

C. Click the “Velg fil” button next to “Data file:” in the red square marked as 2 in Figure 13 and select the data file you want to upload from your computer.

D. Click the “Velg fil” button next to “Config file:” in the red square marked as 2 in Figure 13, and select the config file you want to use. The config file is a JSON file used to parse the data file. An example of a config file is shown in backend -> services -> parser -> metaocean.json in the GitHub project.

E. Click the “Upload” button, marked as 3 with orange outline in Figure 13, to upload the data. A feedback message will appear below the “Upload” button, showing whether the operation succeeded or failed.

![Upload data](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/admin_upload.PNG)
Figure 13

### 4. Sign Out of the System

You can sign out of the system by hovering on your name in the navigation bar, marked as 1 with red outline in Figure 14, and clicking the “Sign out” button marked as 2 with green outline. This can be done from any of the screens. 

![Sign out](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/logout.png)
Figure 14

## Customer

### Visualize a dashboard

Log in to the system as explained in the “Log in to the System” section. This will prompt you to a screen similar to Figure 15, with all the available dashboards. By clicking on the desidered dashboard button, a new screen similar to Figure 16 will appear. Information about this dashboard and the graphs will be available at this page.

![All customer's dashboards](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/customer_all_dashboards.png)
Figure 15

![Chosen customer dashboard](https://github.com/Sanderkk/CustomerDrivenProject/blob/dev/docs/images/user_guide/customer_dashboard.PNG)
Figure 16
