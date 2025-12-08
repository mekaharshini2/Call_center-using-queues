# Call Center Queue Management System

This program simulates a call center using an array-based queue in C++.
It allows receiving calls, handling calls, and displaying the current queue.

Features:
- Add (enqueue) a new call
- Handle (dequeue) the next call
- Display all calls currently in the queue
- Prevents overflow and underflow using queue checks

Queue Details:
- Implemented using a fixed-size array (MAX = 100)
- Uses 'front' and 'rear' pointers
- FIFO (First In First Out) behavior

Structures:
1. Call
   - id
   - callerName
   - issue

2. CallQueue
   - calls[MAX]
   - front, rear
   - isEmpty()
   - isFull()
   - enqueue()
   - dequeue()
   - display()

Functions:
- receiveCall()
- handleCall()
- enqueue()
- dequeue()
- display()

Compilation:
g++ main.cpp -o callcenter

Run:
./callcenter

Menu:
1. Receive Call
2. Handle Call
3. Display Queue
4. Exit
