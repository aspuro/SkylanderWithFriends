# Debugging Log

## Issue 001: Backend Server Failed to Start
Date: YYYY-MM-DD

### Problem
The application failed to start.

### Error Message
Port 8080 is already in use.

### Initial Hypothesis
Another application is using the same port.

### Investigation
Checked which process was using port 8080.

### Root Cause
A previous instance of the backend was still running.

### Solution
Stopped the previous instance.

### Verification
Successfully restarted the backend.

### Lesson Learned
Only one server can listen on the same local
address and port under normal circumstances.