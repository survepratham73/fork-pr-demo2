<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f2f5;
            text-align: center;
            margin: 0;
            padding: 0;
        }

        header {
            background-color: #111827;
            color: white;
            padding: 25px;
        }

        .container {
            margin: 50px auto;
            background: white;
            padding: 30px;
            width: 70%;
            border-radius: 12px;
        }

        button {
            background-color: #2563eb;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 6px;
            cursor: pointer;
        }

        button:hover {
            background-color: #1d4ed8;
        }

        footer {
            background: #111827;
            color: white;
            padding: 15px;
        }
    </style>
</head>

<body>

    <header>
        <h1>Welcome to My Website</h1>
        <p>Learning HTML for DevOps</p>
    </header>

    <div class="container">
        <h2>Hello, World!</h2>

        <p>This is my first HTML webpage.</p>

        <h3>My Skills</h3>
        <ul>
            <li>Linux</li>
            <li>AWS</li>
            <li>Docker</li>
            <li>Git & GitHub</li>
        </ul>

        <button onclick="alert('Welcome to my website!')">
            Click Me
        </button>
    </div>

    <footer>
        <p>Created by Me | 2026</p>
    </footer>

</body>
</html>
