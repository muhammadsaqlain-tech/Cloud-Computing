# Amazon SQS Basics

Amazon SQS is a managed message queue service. It helps two parts of an application talk to each other without waiting for each other.

## Why use a queue?

- One part of the app sends a message to the queue.
- Another part reads the message when it is ready.
- If the second part is busy or down for some time, the message stays in the queue.
- This keeps the parts separate. This is called decoupling.

## Two types of queues

- **Standard queue:** Very fast and almost unlimited messages per second. Messages can sometimes come out of order, and a message can be delivered more than once.
- **FIFO queue:** Messages come in the same order they were sent, and each message is processed only once. It is slower than a standard queue.

## Some important points

- **Visibility timeout:** When a worker reads a message, the message is hidden from other workers for a short time. If the worker does not delete it in that time, the message becomes visible again.
- **Dead-letter queue:** If a message fails again and again, SQS can move it to a separate queue. This helps in finding the problem later.
- The worker should delete the message after finishing the work, so it is not processed again.

## Simple example

A user uploads a photo on a website. The website sends a message to SQS, and a worker later reads it and makes a small thumbnail. The user does not need to wait for the thumbnail to be ready.
