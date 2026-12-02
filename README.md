# Record-IMPLEMENTATION-OF-EROSION-AND-DILATION-USING-OpenCV

## Aim

To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

- Image Erosion
- Image Dilation

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Create a blank image using NumPy.

### Step 3:

Insert text onto the image using OpenCV's text drawing function.

### Step 4:

Display the original image.

### Step 5:

Create a structuring element (kernel) of suitable size.

### Step 6: Image Erosion

- Apply the erosion operation using the created kernel.
- Remove pixels from the boundaries of foreground objects.
- Display the eroded image.

### Step 7: Image Dilation

- Apply the dilation operation using the same kernel.
- Add pixels to the boundaries of foreground objects.
- Display the dilated image.

### Step 8:

Compare the original, eroded, and dilated images.

## Program
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Create a blank black image
img = np.zeros((200, 500), dtype=np.uint8)

# Step 2: Put white text on the image
cv2.putText(img, 'OpenCV', (40, 120),
            cv2.FONT_HERSHEY_SIMPLEX,
            3, 255, 8, cv2.LINE_AA)

# Step 3: Create a structuring element (kernel)
kernel = np.ones((5, 5), np.uint8)

# Step 4: Perform Erosion
erosion = cv2.erode(img, kernel, iterations=1)

# Step 5: Perform Dilation
dilation = cv2.dilate(img, kernel, iterations=1)

# Step 6: Display the images
plt.figure(figsize=(15,5))

plt.subplot(1,3,1)
plt.imshow(img, cmap='gray')
plt.title("Original Image")
plt.axis("off")

plt.subplot(1,3,2)
plt.imshow(erosion, cmap='gray')
plt.title("Erosion")
plt.axis("off")

plt.subplot(1,3,3)
plt.imshow(dilation, cmap='gray')
plt.title("Dilation")
plt.axis("off")

plt.show()
```

## Developed By

**Name: JINITH KUMAR V** 

**Register No: 212225040157** 

## Output

### Original Image

- A text image containing characters is displayed.
- The image serves as the input for morphological processing.

<img width="502" height="231" alt="image" src="https://github.com/user-attachments/assets/22fdc79c-ce6d-4760-a1e7-986851ccbe45" />


### Erosion

- Original image is displayed.
- Eroded image is displayed.
- The thickness of the characters is reduced.
- Object boundaries shrink inward.

<img width="512" height="235" alt="image" src="https://github.com/user-attachments/assets/3ab724bf-9917-4605-aff5-5be351422327" />


### Dilation

- Original image is displayed.
- Dilated image is displayed.
- The thickness of the characters increases.
- Object boundaries expand outward.

<img width="506" height="235" alt="image" src="https://github.com/user-attachments/assets/05ba2103-dc9c-4de5-993f-844c3abe2e78" />


## Result

Thus, the morphological operations **Erosion** and **Dilation** are successfully implemented using OpenCV.
