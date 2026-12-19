
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NIHALEZ</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    height: 100vh;
    background: #000;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
    font-family: monospace;
}

h1 {
    color: #00ff41;
    font-size: clamp(40px, 10vw, 100px);
    letter-spacing: 12px;
    text-shadow:
        0 0 10px #00ff41,
        0 0 30px #00ff41,
        0 0 60px #00ff41;
    animation: glitch 2s infinite;
}

@keyframes glitch {
    0%, 90%, 100% {
        transform: translate(0);
    }
    92% {
        transform: translate(-3px, 2px);
    }
    95% {
        transform: translate(3px, -2px);
    }
}

</style>
</head>

<body>

<h1>NIHALEZ</h1>

</body>
</html>
