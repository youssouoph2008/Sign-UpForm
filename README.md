# Sign Up Form

A simple and responsive **Sign Up Form** built using **HTML, CSS, and JavaScript**.
This project features a clean split-screen layout with an image on the left and a user registration form on the right.

---

## 🚀 Features

* Split-screen layout (image + form)
* Responsive design
* Form validation (basic HTML validation)
* Clean and modern UI
* Easy to customize

---

## 🛠️ Technologies Used

* HTML5
* CSS3 (Flexbox)
* JavaScript (optional for validation and interactivity)

---

## 📂 Project Structure

```
project-folder/
│── index.html
│── style.css
│── index.js
│── logo.png
│── your-image.jpg
```

---

## 📸 Layout

* **Left side:** Full-height background image
* **Right side:** Sign up form with input fields:

  * Username
  * Email
  * Phone Number
  * Password
  * Confirm Password

---

## ⚙️ How to Use

1. Clone or download the repository:

```
git clone https://github.com/youssouoph2008/Sign-UpForm.git
```

2. Open the project folder.

3. Run the project by opening `index.html` in your browser.

---

## 🎨 Customization

* Replace the background image:

```css
.left-side {
    background-image: url('your-image.jpg');
}
```

* Replace the logo:

```html
<img src="logo.png" alt="Logo">
```

* Modify colors and styles in `style.css`.

---

## 📱 Responsive Design

You can improve responsiveness by adding media queries. Example:

```css
@media (max-width: 768px) {
    .main-container {
        flex-direction: column;
    }

    .left-side {
        height: 200px;
    }
}
```

---

## 📌 Future Improvements

* Add JavaScript validation
* Connect to a backend (Node.js / Firebase)
* Improve accessibility
* Add animations

---

## 📄 License

This project is open source and free to use.

---

## 👨‍💻 Author

Created by [Your Name]
