# **Styling in React Using External CSS**

This lecture focuses **only on external CSS styling** in React.

---

## **1. What Is External CSS in React?**

External CSS means writing your CSS in a **separate `.css` file** and linking (importing) it into your React components.

Example:

* Create `style.css`
* Write your styles inside
* Import it in a component using:

```jsx
import "./style.css";
```

This method keeps:

* HTML (JSX) clean
* Styling separate
* Code readable

---

## **2. Why Use External CSS?**

External CSS is useful because it gives you:

### ✔ Clean and organized structure

HTML and CSS remain separate.

### ✔ Reusability

Same CSS file can style multiple components.

### ✔ Fast editing

You update the design just by modifying one file.

---

## **3. How External CSS Works in React**

External CSS in React is the same as normal web development, but you must **import** the file inside the component.

Example:

### **style.css**

```css
.title {
  color: blue;
  font-size: 30px;
}
```

### **App.js**

```jsx
import "./style.css";

function App() {
  return <h1 className="title">Hello React</h1>;
}
```

---

## **4. Global External CSS**

You can create a main stylesheet (like `global.css`) and apply default styles to the whole app.

Example:

### **global.css**

```css
body {
  margin: 0;
  font-family: Arial;
  background-color: #f7f7f7;
}
```

Imported in `index.js`:

```jsx
import "./global.css";
```

This file will apply styles across every component.

---

## **5. External CSS for Individual Components**

You can also create **one CSS file per component**.

Example structure:

```
src/
  components/
    Header.js
    Header.css
    Main.js
    Main.css
    Footer.js
    Footer.css
```

### Header.js

```jsx
import "./Header.css";

export default function Header() {
  return <h1 className="header">This is Header</h1>;
}
```

### Header.css

```css
.header {
  background-color: lightblue;
  padding: 20px;
}
```

---

## **6. Rules to Remember When Using External CSS in React**

### ✔ Use `className` instead of `class`

```jsx
<h1 className="title">Hello</h1>
```

### ✔ Import CSS inside every component that needs it

```jsx
import "./Main.css";
```

### ✔ CSS cascading still works

Global CSS affects all components.
Component CSS affects only elements inside that component (unless class names collide).

---

## **7. Example: Using One Global File + Component Files**

### **global.css**

```css
body {
  font-family: Poppins;
  font-size: 18px;
  color: #222;
}
```

### **Main.css**

```css
.mainBox {
  padding: 30px;
  border: 2px solid black;
  background-color: #fff;
}
```

### **Main.js**

```jsx
import "./Main.css";

export default function Main() {
  return <div className="mainBox">Main Content</div>;
}
```