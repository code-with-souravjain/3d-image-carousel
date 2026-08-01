# 🎠 3D Image Carousel

A responsive **3D Image Carousel** created using **HTML5** and **CSS3**. This project demonstrates the use of modern CSS 3D transforms, perspective, animations, and positioning to create a smooth rotating carousel without using any JavaScript.

## 🚀 Features

* Pure HTML & CSS (No JavaScript)
* 3D rotating image carousel
* Smooth infinite rotation animation
* CSS `perspective` for realistic 3D depth
* `transform-style: preserve-3d` for maintaining 3D child elements
* Images positioned around a circular path using `rotateY()` and `translateZ()`
* Responsive layout
* Clean and beginner-friendly code structure

---

## 🛠️ Technologies Used

* HTML5
* CSS3

---

## ⚙️ How It Works

### 1. Creating the 3D Scene

The outer container (`.carousel-scene`) creates a 3D viewing environment using the `perspective` property.

```css
.carousel-scene{
    perspective: 1000px;
}
```

The `perspective` value determines how much depth is visible. A smaller value creates a stronger 3D effect, while a larger value creates a subtler effect.

---

### 2. Preserving the 3D Space

The carousel container uses:

```css
transform-style: preserve-3d;
```

This allows all child elements to maintain their 3D positions instead of being flattened into a 2D plane.

---

### 3. Positioning Images Around a Circle

Each image is rotated by a fixed angle using `rotateY()` and pushed outward using `translateZ()`.

Example:

```css
.carousel-items:nth-child(1){
    transform: rotateY(0deg) translateZ(500px);
}

.carousel-items:nth-child(2){
    transform: rotateY(45deg) translateZ(500px);
}
```

Since there are **8 images**, each image is separated by **45°** (360° ÷ 8 = 45°).

This places every image evenly around an invisible circular ring.

---

### 4. Infinite Rotation

The carousel rotates continuously using CSS keyframe animation.

```css
@keyframes spini{
    from{
        transform: rotateY(0deg);
    }
    to{
        transform: rotateY(360deg);
    }
}
```

Animation:

```css
animation: spini 25s linear infinite;
```

* **25s** → One complete rotation takes 25 seconds.
* **linear** → Constant rotation speed.
* **infinite** → Keeps rotating forever.

---

### 5. Image Styling

```css
.carousel-items img{
    width:100%;
    height:100%;
    object-fit:cover;
}
```

`object-fit: cover` ensures every image fills its container without distortion.

---

## 📸 Output

The images are arranged in a circular 3D layout and continuously rotate around the Y-axis, creating a realistic 3D carousel effect.

---

## 🎯 Learning Outcomes

This project helped me understand:

* CSS 3D Transformations
* `perspective`
* `transform-style: preserve-3d`
* `rotateY()`
* `translateZ()`
* CSS Animations
* Keyframes
* Absolute Positioning
* Responsive Layout Design

---

## 👨‍💻 Author

**Sourav Jain**

If you found this project useful, feel free to ⭐ the repository.
