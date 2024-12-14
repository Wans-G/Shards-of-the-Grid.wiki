## Step 1 Download/Install GIMP:

https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.gimp.org/downloads/&ved=2ahUKEwjz8bvA5KaKAxWHCnkGHVNmBp4QjBB6BAgQEAE&usg=AOvVaw112iU1L3BAGTHA08NMvCmg

## Step 2 Use GPT to generate an image for you
Example prompt:

```
Create a map icon for my fantasy game. the map should be worn looking. Make sure there is a green background so i can paint it out later. 
```

![image](https://github.com/user-attachments/assets/4b20ec40-a7d8-4c1c-aa44-b3c401ca5f7b)


## Step 3 Use GIMP to make transparent PNG

### OpenGIMP

### Drag the downlaoded GPT icon into GIMP
![image](https://github.com/user-attachments/assets/8f40239b-b5e9-43f6-a5c5-c12a0a8f9493)

###Make sure to add an alpha channel if it does not exist. 
#### On the right hand side you should see layers
![image](https://github.com/user-attachments/assets/d660e77a-dce5-4ef4-b7d5-f3715a2aa3cc)

#### Right click and select `Add alpha channel`
If it is already greyed out, you are good!

![image](https://github.com/user-attachments/assets/3cd10b76-0f02-405e-a10d-9c459d64636e)

### Select `Tools` -> `Selection Tools` -> `Fuzzy Select`

### Remove the desired area
Click on the area you want to remove, then drag, you'll see the selection change. Make sure you don't delete a section you want to keep. You may need to be more precise with areas closer to teh object of interest. There are other selection tools as well for more precision.

Use the delete key to remove the selected region



