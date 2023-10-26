** **Content below dated to June 2023**

Loading a new PModule is not quite as simple as changing a couple of file paths unfortunately, as the Unity app will also need to be rebuilt to reflect the new docker output folder location it should read from.

After saving the new PModule version to a location:
1. Open the CoBe codebase's pmodulesettings.py file (location: C:\Users\David\Desktop\CoBe\cobe\settings\pmodulesettings.py)
2. Alter the variable definitions of the first five variables in the file according to the new construction: 
    1. root_folder
    2. output_folder
    3. tar_file
    4. root_folder_on_container
    5. docker_image_name
3. Save and close
4. Open the RenderSettings.cs file (location: C:\Users\David\Desktop\CoBe-Unity\Assets\Scripts\RenderSettings.cs)
5. Change the folder_path variable to hold the same location as the output_folder variable in the pmodulesettings.py file (as changed in step 2.ii.)
6. Save and close
7. Delete everything in the Build folder (location: C:\Users\David\Desktop\Build)
8. Open the Unity Editor (pinned to the task bar) and select the CoBe-Unity project
9. Using the top bar of the Unity Editor window, navigate to File --> Build Settings
10. Verify that the Scenes/Main checkbox is checked at the top of the pop-up window, and nothing else (if there even are other options)
11. At the bottom right, click the "build" button, and then select the Build folder
12. After the build has completed, close the Unity Editor
13. The transition is complete