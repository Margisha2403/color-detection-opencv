# 🎨 Color Detection using OpenCV

This project detects and identifies colors from an image using **Python**, **OpenCV**, and **Pandas**.
When the user double-clicks on any pixel in the image, the program calculates the closest matching color name using RGB values from a dataset.

---

## 📌 Features

* Detect color name from any pixel in an image
* Displays **RGB values** of the selected color
* Uses a dataset of color names and RGB values (`colors.csv`)
* Interactive **double-click color detection**
* Simple implementation of **computer vision concepts**

---

## 🛠 Technologies Used

* **Python**
* **OpenCV**
* **NumPy**
* **Pandas**

---

## 📂 Project Structure

```
color-detection-opencv
│
├── color_detection.py
├── colors.csv
├── colorpic.jpg
└── README.md
```

---

## ▶ How to Run the Project

### 1️⃣ Install Required Libraries

```bash
pip install opencv-python pandas numpy
```

### 2️⃣ Run the Program

```bash
python color_detection.py -i colorpic.jpg
```

### 3️⃣ Detect Colors

* An image window will open.
* **Double-click anywhere on the image**.
* The program will display:

```
Color Name | RGB Values
```

Example:

```
Blue (R=0 G=0 B=255)
```

---

## 📊 How It Works

1. The image is loaded using **OpenCV**.
2. When the user double-clicks on the image, the program reads the pixel's **RGB values**.
3. It compares these values with the dataset in **colors.csv**.
4. The program calculates the **minimum distance** between RGB values to find the closest color name.

Distance formula used:

```
d = |R-Ri| + |G-Gi| + |B-Bi|
```

The color with the smallest distance is selected.

---

## 📷 Example Output

When a color is selected, the program displays a rectangle showing:

* Color Name
* RGB Values

---

## 🚀 Future Improvements

* Real-time color detection using webcam
* GUI interface using Tkinter
* Export detected colors
* Mobile camera color detection

---

## 👩‍💻 Author

Developed as a **Computer Vision mini-project using Python and OpenCV**.
