<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>You're Invited!</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    text-align: center;
    background: linear-gradient(to right, #ff758c, #ff7eb3);
    color: white;
}

.container {
    padding: 50px 20px;
}

h1 {
    font-size: 3em;
}

.details {
    margin-top: 30px;
    font-size: 1.3em;
}

button {
    padding: 15px 30px;
    font-size: 1em;
    border: none;
    border-radius: 30px;
    background: white;
    color: #ff4f81;
    cursor: pointer;
    margin-top: 30px;
}

button:hover {
    background: #ffe6ec;
}
</style>
</head>

<body>

<audio autoplay loop>
    <source src="your-music-file.mp3" type="audio/mpeg">
</audio>

<div class="container">
    <h1>🎉 You're Invited! 🎉</h1>
    
    <div class="details">
        <p><strong>Event:</strong> Birthday Celebration</p>
        <p><strong>Date:</strong> 25 March 2026</p>
        <p><strong>Time:</strong> 18:00</p>
        <p><strong>Location:</strong> Luanda, Angola</p>
    </div>

    <button onclick="alert('We can’t wait to see you! ❤️')">
        RSVP Now
    </button>
</div>

</body>
</html>
