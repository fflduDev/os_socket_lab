# Socket Lab Assignment

Using the provided `.c` source files, complete the following exercises to explore inter-process communication using sockets in C.

---

## Part A — Compile & Run

Compile both the server and client programs. Open two separate shell sessions and run them simultaneously, starting the server first, then the client. Capture and display the output from both terminals.

---

## Part B — *(See Instructor Notes)*

---

## Part C — Modifications

Make the following changes to the source code. Remember to recompile both programs after making any modifications.

### 1. Server Changes
- Change the message the server sends to the client.
- Add a counter variable to the server code and include its current value in each message sent to the client.
- Observe the counter incrementing across connections as the server continues running.

### 2. Client Changes
- Add a `sleep()` call so the client waits 5–10 seconds after starting before connecting to the server.

### 3. Observe Running Processes
With both the server and client running, open a third shell and run:

```bash
htop
```

This will display both processes along with their PIDs. Capture a screenshot of this output.

---

## Part D — Code Walkthrough Document

In a separate document, write a descriptive paragraph for each program (server and client) explaining what is happening line by line in the code. Focus on clarity — describe the purpose of each major section, what system calls are being made, and why.

---

## Deliverables

1. Screenshot of the communication between the server and client, including the updated message with the counter value.
2. Screenshot of the `htop` output showing both processes running simultaneously with their PIDs visible.
3. Written document (Part D) describing the functionality of both the server and client code, line by line.
