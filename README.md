# Ex09 Event Registration Web Application

Date : 02/12/2026

Name : Krishna Prasath 

Register Number : 26017238

Department : Information Technology

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:

## CODE:

### HTML (index.html)

```html
<!DOCTYPE html>
<html>
<head>
    <title>Event Registration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h2>TechConnect 2026</h2>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#register">Register</a>
    </nav>
</header>

<section id="home">
    <h1>Welcome to TechConnect 2026</h1>
    <p>Join us for an exciting technology event!</p>
    <a href="#register"><button>Register Now</button></a>
</section>

<section id="about">
    <h2>About the Event</h2>
    <p>Learn new technologies and share ideas.</p>
    <p>Date: December 20, 2026</p>
    <p>Time: 9:00 AM to 4:00 PM</p>
    <p>Venue: Chennai, Tamil Nadu</p>
</section>

<section id="register">
    <h2>Registration Form</h2>
    <form id="myForm">
        <input type="text" id="name" placeholder="Enter Name" required>
        <input type="email" id="email" placeholder="Enter Email" required>
        <input type="text" id="college" placeholder="Enter College" required>

        <select id="ticket" required>
            <option value="">Select Ticket</option>
            <option>Student Pass</option>
            <option>General Pass</option>
        </select>

        <button type="submit">Submit</button>
    </form>
    <p id="message"></p>
</section>

<footer>
    <p>Copyright 2026 TechConnect</p>
</footer>

<script src="script.js"></script>
</body>
</html>
```

### CSS (style.css)

```css
body {
    font-family: Arial;
    margin: 0;
    background: #f4f1ff;
}

header {
    background: #25165c;
    color: white;
    padding: 20px;
    display: flex;
    justify-content: space-between;
}

nav a {
    color: white;
    margin: 10px;
    text-decoration: none;
}

section {
    padding: 40px;
    text-align: center;
}

#home {
    background: #7657ed;
    color: white;
}

button {
    background: #7657ed;
    color: white;
    padding: 12px 25px;
    border: none;
    cursor: pointer;
}

form {
    background: white;
    padding: 25px;
    max-width: 300px;
    margin: auto;
}

input, select {
    width: 100%;
    padding: 10px;
    margin: 10px 0;
    box-sizing: border-box;
}

footer {
    background: #25165c;
    color: white;
    text-align: center;
    padding: 15px;
}
```

### JAVASCRIPT (script.js)

```javascript
document.getElementById("myForm").onsubmit = function(event) {
    event.preventDefault();

    let name = document.getElementById("name").value;

    document.getElementById("message").innerHTML =
        "Thank you " + name + "! Registration Successful.";

    this.reset();
};
```

## WEBSITE URL :

https://eventregistration.wasmer.app/

## OUTPUT:

<img width="1905" height="961" alt="image" src="https://github.com/user-attachments/assets/16b6c2c7-15fa-4590-885a-286915f617b5" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
