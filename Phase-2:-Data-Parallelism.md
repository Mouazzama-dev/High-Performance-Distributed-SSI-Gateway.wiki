# Data Parallelism in Blockchain Operations

Data Parallelism is a form of parallel computing where tasks are divided into smaller sub-tasks, which are then executed concurrently across multiple processing units (e.g., workers). This approach allows for the simultaneous processing of multiple chunks of data, improving efficiency and reducing overall execution time.

## Overview

In the context of blockchain transactions, data parallelism can be employed to divide the workload across multiple workers, each of which handles a portion of the total operations. In the code example presented, the goal is to process multiple blockchain transactions (e.g., device actions like "SWITCH_ON", "MOVE_UP") in parallel, thereby speeding up the overall transaction process.

## Workflow
Workload Splitting: The total workload is first split into chunks based on the number of workers (e.g., 4 workers in the example). Each worker is responsible for a specific subset of the workload.
Worker Execution: Each worker runs in its own process and handles a portion of the workload. The worker processes its assigned transactions, verifying necessary permissions, and sending them to the blockchain.
Batch Processing: Transactions are grouped into batches. Once a batch reaches the defined size, it is sent to the blockchain. In case of transaction failure, retries are attempted, ensuring the transaction is eventually confirmed.
Completion and Synchronization: After all workers finish processing their chunks of data, they report back with the results. The main process then calculates the total duration of the job, marking the end of the parallel operation.

## Example Output

In the example, there are four workers, each processing a set of transactions. Below is a summary of the worker outputs and the overall duration:

Worker 0: Processed 50 transactions and completed in 8.01 seconds.
Worker 1: Processed 50 transactions with retries and completed in 19.11 seconds.
Worker 2: Processed 50 transactions and completed in 7.50 seconds.
Worker 3: Processed 50 transactions and completed in 18.57 seconds.

The total duration for all workers combined was 25.83 seconds, showing the time it took for the entire workload to be processed by all workers.
<img width="1235" height="767" alt="image" src="https://github.com/user-attachments/assets/bbf2d12d-f61b-4399-a70b-f5eb687bea39" />


## Performance Insights

Data parallelism significantly speeds up the operation, especially when the workload is large and can be divided effectively among multiple workers. The workers process their respective chunks in parallel, reducing the total execution time compared to sequential processing.

While Worker 1 took longer due to retries, the overall execution time is still optimized through parallel execution, as seen in the total duration of 25.83 seconds for all workers to complete.

## Blockchain Transaction Handling

The sendBatchToBlockchain function is responsible for sending the grouped transactions (batches) to the Ethereum blockchain. Each transaction includes the operation details (e.g., MOVE_UP, SWITCH_ON) and is logged using the logBatch function from the smart contract. The retries ensure robustness in case of transaction failures, making the process fault-tolerant.

## In the parallel model:

Each worker independently performs the DID verification (via the runOperation() function) on the chunk of data assigned to it.
The DID verification logic is the same as in the sequential model but done in parallel across multiple workers. Each worker checks if the device is authorized and then processes its assigned transactions.
Once a worker finishes processing its data chunk, it sends the corresponding transactions to the blockchain in parallel with other workers.

## Commands to run Data Parallelism:
` source hpc_env/bin/activate `
`cd src/data/`
` node main.js`