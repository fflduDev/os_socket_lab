# Socket Lab Assignment

## Overview
Using the provided `.c` source files, complete the following exercises to explore inter-process communication using sockets in C.

---

## Part A — Compile & Run
1. **Compile** both the server and client programs.
2. **Open two separate shell sessions** and run them simultaneously.
3. **Execution Order:** Start the server first, then the client.
4. **Capture** and display the output from both terminals.

---

## Part B — Modifications
Make the following changes to the source code. Remember to recompile and restart both programs after making any modifications.

### 1. Server Changes
* **Message Update:** Change the message the server sends to the client.
* **Counter Implementation:** Add a counter variable to the server code and include its current value in each message sent to the client.
* **Persistence:** Observe the counter incrementing across connections as the server continues running.

### 2. Client Changes
* **Delay:** Add a `sleep()` call so the client waits 5–10 seconds after starting before sending its message to the server.
* **Process Monitoring:** With both processes running, open a new shell and run `htop` to observe both processes and their PIDs.
* **Evidence:** Capture a screenshot of the `htop` output showing both processes running.

---

## Part D — Code Walkthrough Document
Write a brief code review describing what happens in both the server and client programs, including:
* How the socket is created and bound.
* How messages are sent and received.
* How the counter increments in the server.
* How the client sleeps and sends its message.

---

## Deliverables
1.  **Communication Screenshot:** Showing the updated message and counter value between processes.
2.  **htop Screenshot:** Showing both processes running simultaneously with PIDs visible.
3.  **Written Document:** The Part D walkthrough describing the code functionality.
