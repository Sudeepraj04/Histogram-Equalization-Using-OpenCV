# Histogram Equalization Using OpenCV (Grayscale & Color Images)

---

## Aim

To write a Python program using OpenCV to perform histogram equalization on both grayscale and color images to enhance image contrast and brightness.

The program performs the following operations:

- Read and display a grayscale image  
- Plot histogram of the grayscale image  
- Apply histogram equalization on grayscale image  
- Read and display a color image  
- Plot histogram of B, G, R channels  
- Convert image to HSV color space  
- Apply histogram equalization on the Value (V) channel  
- Convert the enhanced image back to BGR format  
- Display original and enhanced images with histograms  

---

## Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  
- NumPy  
- Matplotlib  

---

## Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the image `parrot.jpg` in grayscale format.

### Step 3:
Display the grayscale image and plot its histogram.

### Step 4:
Apply histogram equalization using `cv2.equalizeHist()` to enhance contrast.

### Step 5:
Display original grayscale image, its histogram, enhanced image, and its histogram using a 2 × 2 grid.

### Step 6:
Read the same image in color format.

### Step 7:
Split the image into B, G, R channels and plot their histograms.

### Step 8:
Convert the image from BGR to HSV color space.

### Step 9:
Apply histogram equalization on the V (Value) channel.

### Step 10:
Merge the channels and convert the image back to BGR format.

### Step 11:
Display original color image, histogram, enhanced image, and enhanced histogram using a 2 × 2 grid.

---

## Program

### Developed By:
## Name: SUDEEP RAJ CR
## Register No: 212224040333
```.PY

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Read image in grayscale
img = cv2.imread('photo.jpeg', cv2.IMREAD_GRAYSCALE)

# Display Original Image
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.show()

# Display Original Histogram
plt.hist(img.ravel(), 256, range=[0, 256])
plt.title('Original Image')
plt.show()

# Histogram Equalization
img_eq = cv2.equalizeHist(img)

# Display Equalized Histogram
plt.hist(img_eq.ravel(), 256, range=[0, 256])
plt.title('Equalized Histogram')
plt.show()

# Display Equalized Image
plt.imshow(img_eq, cmap='gray')
plt.title('Original Image')
plt.show()

# Read Color Image
img = cv2.imread('pic.jpeg', cv2.IMREAD_COLOR)

# Convert BGR to HSV
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)

# Apply Histogram Equalization to V channel
img_hsv[:, :, 2] = cv2.equalizeHist(img_hsv[:, :, 2])

# Convert HSV to BGR
img_eq = cv2.cvtColor(img_hsv, cv2.COLOR_HSV2BGR)

# Display Equalized Image
plt.imshow(img_eq[:, :, ::-1])
plt.title('Equalized Image')
plt.show()

# Display Histogram Equalized
plt.hist(img_eq.ravel(), 256, range=[0, 256])
plt.title('Histogram Equalized')
plt.show()

# Display Original and Equalized Images
plt.figure(figsize=(20, 10))

plt.subplot(221)
plt.imshow(img[:, :, ::-1])
plt.title('Original Color Image')

plt.subplot(222)
plt.imshow(img_eq[:, :, ::-1])
plt.title('Equalized Image')

plt.show()

# Display Original and Equalized Histograms
plt.figure(figsize=[15, 4])

plt.subplot(121)
plt.hist(img.ravel(), 256, range=[0, 256])
plt.title('Original Image')

plt.subplot(122)
plt.hist(img_eq.ravel(), 256, range=[0, 256])
plt.title('Histogram Equalized')

plt.show()

```
##  Output

### Grayscale Histogram Equalization
<img width="597" height="562" alt="image" src="https://github.com/user-attachments/assets/d51ecc0e-90ac-40b9-999c-dacc99dc09af" />
<img width="868" height="550" alt="image" src="https://github.com/user-attachments/assets/e4b49bf3-553f-4403-b1f3-e2bb573a5578" />
<img width="837" height="587" alt="image" src="https://github.com/user-attachments/assets/7aaa02fe-16e7-44f5-a4d2-ee6254008687" />
<img width="617" height="555" alt="image" src="https://github.com/user-attachments/assets/3a02dff9-6943-4dec-86f3-797f6db1dc5f" />

### Color Image Histogram Equalization
<img width="568" height="541" alt="image" src="https://github.com/user-attachments/assets/b22ab911-5e66-4b83-a5d4-2e6ac7f84a96" />
<img width="806" height="537" alt="image" src="https://github.com/user-attachments/assets/3aa63781-3bb2-4705-b992-9c80c7133085" />
<img width="1366" height="517" alt="image" src="https://github.com/user-attachments/assets/4607d5c2-3026-4f74-8623-1f765ecc7f3d" />
<img width="1372" height="455" alt="image" src="https://github.com/user-attachments/assets/8408a094-73fb-4a2e-9ee3-e08a8b01fd38" />

---

## Result

Thus, histogram equalization is successfully performed on both grayscale and color images using OpenCV. The contrast and brightness of the images are significantly improved, enhancing visual quality and feature visibility.
