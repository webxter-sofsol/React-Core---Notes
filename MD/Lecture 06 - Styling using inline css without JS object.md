# **Inline Styling in React WITHOUT JavaScript Object**

In the previous lecture, you learned how to style using a **JavaScript object**.
Now we learn the second method:

👉 Applying **inline CSS directly inside JSX**
👉 Using **double curly braces**
👉 Without creating a separate style object

---

## **1. What Does “Inline Styling Without JS Object” Mean?**

Normally, inline styling in React uses a JavaScript object like:

```jsx
const styleObj = { color: "red" };
<h1 style={styleObj}>Hello</h1>
```

But in this lecture, we learn how to write the entire style **directly inside JSX**:

```jsx
<h1 style={{ color: "red", fontSize: "25px" }}>Hello</h1>
```

Here:

* outer `{ }` → tells React you are writing JavaScript
* inner `{ }` → the actual style object
* this is why we write **double curly braces**

You are NOT creating a separate JS style object.
Everything is written inline.

---

## **2. Why Use Inline Styling Without a JS Object?**

This method is useful when:

### You want to apply 1–3 quick styles

### You don’t want to create a variable

### You don’t need dynamic styling

### You want fast, temporary design fixes

---

## **3. Syntax: How to Write Inline Styles Without JS Object**

React requires camelCase for CSS properties.

Example:

### ❌ Wrong CSS (normal HTML way)

```jsx
<h1 style="color: red">Hello</h1>
```

### Correct React way

```jsx
<h1 style={{ color: "red" }}>Hello</h1>
```

---

## **4. Basic Example**

```jsx
function Footer() {
  return (
    <h2 style={{ backgroundColor: "black", color: "white", padding: "15px" }}>
      This is Footer
    </h2>
  );
}
```

All styling is written directly inside the `style` attribute.

---

## **5. CamelCase Is Important**

React uses JavaScript, so CSS properties must be camelCase:

| HTML CSS         | React Inline Style |
| ---------------- | ------------------ |
| background-color | backgroundColor    |
| font-size        | fontSize           |
| text-align       | textAlign          |
| border-radius    | borderRadius       |

Example:

```jsx
<div style={{ borderRadius: "10px" }}>Box</div>
```

---

## **6. Multiple Properties Example**

```jsx
<div
  style={{
    padding: "20px",
    margin: "10px",
    backgroundColor: "#f4f4f4",
    textAlign: "center"
  }}
>
  Inline Styling Example
</div>
```

This is the most common use case.

---

## **7. When Should You Use This Method?**

Use inline styling without object when:

### small, simple styling

### quick testing

### footer/header where only 1–2 changes required

### no dynamic conditions needed

---

## **8. When Should You Avoid It?**

Do NOT use this method when:

### ❌ styles are long

### ❌ you want to reuse styles

### ❌ you need hover or media queries

### ❌ you want a clean UI code

For such cases use:

* External CSS
* CSS Modules
* Styled components

---

## **9. Example: All Three Styling Methods Together**

```jsx
function Example() {
  const dynamicStyle = { color: "blue" };

  return (
    <div>
      {/* JS object method */}
      <h1 style={dynamicStyle}>Header (JS Object)</h1>

      {/* Inline without JS object method */}
      <p style={{ marginTop: "20px" }}>
        This is inline styling without creating a style object.
      </p>

      {/* External CSS */}
      <button className="btn">Click Me</button>
    </div>
  );
}
```