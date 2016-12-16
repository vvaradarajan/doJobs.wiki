# doJobs
## Overview
This project is an approach to doing jobs concurrently.
The approach is provide each job with sufficient intelligence on when to start and signal when it is complete. Using this simple approach, each job is implemented in a separate thread which simply waits until its start conditions are met, starts and signals the finish.
One of the paradigms used is to be as 'un-coordinated' as possible. In this manner the code is simplified in that the processing and code is within each job itself.

## Algorithm
### preamble
Let a,b,c,d,e be five jobs to be exected. Define the Starting conditions for each job (synonym to predecessor, pre-condition etc) as completion of other jobs. In this case the following example is chosen:<br/>
a => {c,d,e}  - i.e. Job a can be started if c,d,e are complete.<br/>
b => {c,d,e}<br/>
c => {d,e}<br/>
d =>{}<br/>
e =>{}<br/>

The obvious solution to parallel execution here is: {d,e} => {c} => {a,b}. The jobs in each set are executed in parallel.

### Details
1. Each job is defined as \:
  1. Starting Conditions (The set of messages that this job looks for before starting - such as other jobs completing)
      1. There must be at least one starting condition. The default is 'start'.
  2. Job execution
  3. Post messages at during job execution.
      1. There must be at least one message posted. The default is 'complete'.
2. Jobs start execution in their own thread space once their starting conditions are satisfied.
3. There exists a message center, where jobs look for messages at some interval

## Implementation
### Version 1.0
There are three basic modules:

1. Initiator: This module creates the job threads, and passes to each its starting conditions. Each job is given an id.
2. Job Class: This is an abstract class, that contains the following methods:
      1. Ready, - a boolean indicating that the job can be started.
      2. TestIfReady -  calls Ready in a 'wait' loop until ready is true. It then calls 'execute' and on completion posts a message in the message center.
      3. postMessage - posts message to the message center
3. Message Center: This class holds a message set containing messages. Each message also has the job Id of the job posting the message. The class has two methods:
      1. Post Message - adds a message to the message set
      2. Is Message Posted - Returns true if a specified message has been posted to the Message Center.

### Initiator
This module contains the main procedure that is executed on startup. It sets up the jobs and the Message broker modules.

The setup for jobs is:  

1. Read a text file(or databasse) which contains job info with one job per line.
2. The line format is:  
		a. jobId:jobClass:{json string, which also contains the pre-requisite jobs or job workflow}  
3. The file is read, and each job is started with the json string and the Message broker as parameters

##Appendix I
### Steps to deploy(for now):

1. Clone repository into Eclipse (File->import from Git ..)
2. Build (maven build of the pom file):
          a. Two artifacts in the target directory (lib directory and doJobs-1.0.jar) should be copied to directory on the deployment machine.
          b. In that directory 'java -jar doJobs-1.0.jar'. This starts the job