# **Styling in React Using JavaScript Objects (Inline Styling)**

In this lecture, we learn how to style React components using **JavaScript objects**, also called **inline styling**.

---

## **1. What Is Inline Styling in React?**

Inline styling means applying CSS **directly inside JSX** using the `style` attribute.

But in React, `style` **must be written as a JavaScript object**, not as normal CSS text.

Example:

```jsx
<h1 style={{ color: "red" }}>Hello</h1>
```

---

## **2. Why Use JavaScript Object Styling?**

Inline styling is useful when:

### You want to apply style quickly

### You want dynamic styling (change color on click, hover, state)

### You don’t want to create a separate CSS file

However, you should not use it for big designs.
It is best for **small, quick styles** or **dynamic styles**.

---

## **3. How to Write CSS in JavaScript Object (Very Important)**

JavaScript objects require:

### Properties written in **camelCase**

❌ `background-color`
`backgroundColor`

### Values must be in **quotes**

❌ `backgroundColor: red`
`backgroundColor: "red"`

---

## **4. Basic Inline Style Example**

```jsx
function Header() {
  const titleStyle = {
    color: "blue",
    backgroundColor: "lightgray",
    padding: "10px"
  };

  return <h1 style={titleStyle}>Header Section</h1>;
}
```

---

## **5. Inline Style Without Using Object Variable**

You can write the object directly inside JSX:

```jsx
<h2 style={{ marginTop: "20px", color: "green" }}>Welcome</h2>
```

But this is used only when you have 1–2 properties.

---

## **6. Dynamic Styling Using JavaScript Object**

You can change styling based on state or conditions.

Example:

```jsx
function Button() {
  const isActive = true;

  const btnStyle = {
    backgroundColor: isActive ? "green" : "gray",
    color: "white",
    padding: "10px 20px"
  };

  return <button style={btnStyle}>Click Me</button>;
}
```

---

## **7. Combining External CSS + Inline JS Object**

You can use both together.

Example:

```jsx
import "./App.css";

function App() {
  return (
    <div className="box" style={{ borderRadius: "10px" }}>
      Hello React
    </div>
  );
}
```

---

## **8. When Should You Use Inline Styling?**

Use inline object styling when:

### you need dynamic styling

### you want to quickly test a style

### only 1–2 properties are needed

### style depends on React state

---

## **9. When Should You Avoid Inline Styling?**

Avoid inline object styling when:

### ❌ designing a full page

### ❌ complex layout or large styles

### ❌ repeated styles across many components

### ❌ needing hover, animations, media queries

For these cases use CSS / CSS Modules.

---