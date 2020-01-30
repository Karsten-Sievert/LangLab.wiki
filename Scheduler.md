# Scheduler

The Scheduler controls the order of operations:

It is initialized with a learning modeID and a packageID.
Based on phrase::score values for the package it selects the next phrase to be learned.
Then it executes the operations described in modeID