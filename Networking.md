We are going to use Ping to test the Network functionality. We are going to build a Simple webserver on this OS.

Title Idea: How to Test Your Network & Build a Simple Web Server in 2 Minutes!
[0:00 - 0:20] Intro
(Visual: Host on camera, energetic and welcoming. Screen overlay shows terminal icons and a browser.)
Host: "Ever wondered how to quickly check if your network is actually working, and then spin up a live web server on your machine in under two minutes? Today, we’re doing both. First, we’ll use the classic ping command to test our connection, and then we’ll build a simple web server right from the terminal. Let’s jump in!"
[0:20 - 1:15] Part 1: Testing Network Functionality with Ping
(Visual: Screen recording of a terminal/command prompt opening.)
Host: "Before we host anything, we need to make sure our operating system's network stack is alive and kicking. Open up your terminal or command prompt.
First, we test the local loopback address. Type ping 127.0.0.1 and hit enter.
(Visual: Highlight the 127.0.0.1 command and the incoming replies.)
If you see replies coming back with zero percent packet loss, great—your computer's internal networking software works.
Next, let’s check if we can reach the outside world. Type ping 8.8.8.8—that’s Google’s public DNS server.
(Visual: Show the ping results running, highlighting 0% packet loss and the time= in milliseconds.)
Look at two things here: packet loss and latency. We want 0% packet loss and low millisecond times. If you’re on Linux or macOS, press Ctrl + C to stop it. Now that we know our network is solid, let’s build our server."
[1:15 - 2:10] Part 2: Building a Simple Web Server
(Visual: Clear the terminal screen. Create a quick index.html file or navigate to a folder.)
Host: "You don’t need heavy software to run a basic web server. Most systems already have Python installed, which comes with a built-in HTTP server module.
First, navigate to the folder you want to share. Let's make a quick index.html file that just says 'Hello World!' so we have something to look at.
(Visual: Type echo "<h1>Hello World!</h1>" > index.html and press enter.)
Now, run this single command: python3 -m http.server 8000.
(Visual: Highlight the command and the output Serving HTTP on 0.0.0.0 port 8000.)
And just like that, your web server is live on port 8000!"
[2:10 - 2:40] Part 3: Testing the Server & Outro
(Visual: Split screen—terminal on the left, web browser opening on the right.)
Host: "Let’s test it. Open your browser and go to http://localhost:8000.
(Visual: The browser loads the 'Hello World!' page, and the terminal logs a 200 OK GET request.)
Boom! There’s our page, and you can even see the live request log popping up in our terminal. Remember, ping checks if a machine is reachable, while your browser confirms the web port is actually serving content.