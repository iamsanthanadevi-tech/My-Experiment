# EX01 Developing a Simple Webserver

# Date:15-11-2026
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM
## PYTHON PROGRAM

```python
from http.server import HTTPServer, SimpleHTTPRequestHandler

HOST = "127.0.0.1"
PORT = 8000

server = HTTPServer((HOST, PORT), SimpleHTTPRequestHandler)

print("TCP/IP Web Server Started!")
print(f"Open your browser: http://{HOST}:{PORT}")

try:
    server.serve_forever()
except KeyboardInterrupt:
    print("Server stopped.")
    server.server_close()
```
## HTML PROGRAM

```html
<!DOCTYPE html>
<html>
<head>
    <title>TCP/IP Protocol Suite</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>TCP/IP Protocol Suite</h1>
        <p>Understanding Network Communication</p>
    </header>

    <nav>
        <a href="#application">Application Layer</a>
        <a href="#transport">Transport Layer</a>
        <a href="#internet">Internet Layer</a>
        <a href="#network">Network Access Layer</a>
    </nav>

    <main>
        <section id="application">
            <h2>1. Application Layer</h2>
            <p>Provides network services to user applications.</p>
            <p>Protocols: HTTP, FTP, SMTP, DNS</p>
        </section>

        <section id="transport">
            <h2>2. Transport Layer</h2>
            <p>Provides end-to-end communication between devices.</p>
            <p>Protocols: TCP and UDP</p>
        </section>

        <section id="internet">
            <h2>3. Internet Layer</h2>
            <p>Handles logical addressing and routing of data packets.</p>
            <p>Protocols: IP, ICMP, ARP</p>
        </section>

        <section id="network">
            <h2>4. Network Access Layer</h2>
            <p>Handles physical transmission of data through the network.</p>
            <p>Technologies: Ethernet and Wi-Fi</p>
        </section>
    </main>

    <footer>
        <p>TCP/IP Protocol Suite - Simple Web Server Experiment</p>
    </footer>

</body>
</html>
```
## CSS PROGRAM

```css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f0f4f8;
    color: #333;
}

header {
    background-color: #003366;
    color: white;
    text-align: center;
    padding: 25px;
}

header h1 {
    margin-bottom: 10px;
}

nav {
    background-color: #00509e;
    text-align: center;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-weight: bold;
}

nav a:hover {
    color: yellow;
}

main {
    width: 85%;
    margin: 25px auto;
}

section {
    background-color: white;
    padding: 20px;
    margin-bottom: 20px;
    border-left: 5px solid #00509e;
    border-radius: 8px;
}

section h2 {
    color: #003366;
}

footer {
    background-color: #003366;
    color: white;
    text-align: center;
    padding: 15px;
}
```

# OUTPUT

## Webpage Output

![TCP/IP Protocol Suite](TCP%20AND%20IP.png)

## Terminal Output

![Terminal Output](<img width="1912" height="1012" alt="terminal_output png" src="https://github.com/user-attachments/assets/3b7af6d6-8f9f-4b8b-a230-ee31126abab2" />


# RESULT

Thus, the simple web server was successfully developed and executed in localhost (127.0.0.1:8000) to serve HTML pages and display the TCP/IP Protocol Suite protocols.
