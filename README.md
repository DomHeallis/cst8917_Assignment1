## Dom Heallis - 040728287 - February 11th, 2026
## CST8917 - Assignment 1

# Part 1: Paper Summary

### Main Argument: What is the central thesis of the paper? What do the authors mean by "one step forward, two steps back"?

The thesis is that today’s serverless offerings Functions-as-a-Service like AWS Lambda and Azure Functions deliver a real breakthrough in operational simplicity and autoscaling, but they do so by imposing architectural constraints that make them a poor fit for the kinds of systems where modern innovation happens.

One step forward: FaaS makes compute truly autoscaling and pay-per-use for user code, reducing provisioning and operations overload.

Two steps back: The model is built in a way that 2 things happen. 1. It makes data access inefficient and 2. it makes distributed coordination and stateful services hard or expensive/slow, which undercuts the cloud’s potential as a platform for new data systems and distributed software.

Serverless improves how you deploy and scale code, but it often worsens what you can build efficiently especially anything that needs fast data movement, locality, state, or low-latency coordination.

### Key Limitations Identified: Summarize the specific limitations the authors identify with first-generation serverless/FaaS platforms.

<u>Execution time constraints</u>

Functions are short-lived, at the time of this article, roughly 15 minutes max runtime. 
Even if a platform sometimes reuses a “warm” environment, there’s no guarantee the next invocation lands on the same VM, so programmers can’t safely rely on in-memory state across calls. This pushes developers toward external storage for state, which adds latency and cost.

<u> Communication & network limitations (I/O bottlenecks + lack of direct addressability)</u>

I/O bottlenecks:
Functions communicate with storage systems over the network, and the bandwidth is limited. When many functions run at once, they may share the same network resources, reducing performance even more. This makes data access slower than it would be on local storage.

Lack of direct addressability:
Functions cannot directly communicate with each other over the network like traditional servers can. Instead, they must communicate through storage services like S3 or DynamoDB. This makes coordination much slower and less efficient than direct messaging between machines.

<u> The “data shipping” anti-pattern (moving data to code vs. code to data) </u>

The authors argue that FaaS forces a “data shipping” model, where data is constantly moved to the function, processed, and then written back to storage.
Instead of moving code closer to where data lives, FaaS pulls large amounts of data over the network each time a function runs. This increases latency, bandwidth usage, and cost. For data-intensive workloads (like machine learning training), most of the time can be spent just transferring data rather than computing.
This often defeats locality and caching, meaning you repeatedly pay the latency/bandwidth/cost of moving data over the network and reloading state.

In data-heavy workloads (their ML training example), the time is dominated by fetching batches from remote storage rather than computation.

<u> Limited hardware access (no GPUs / specialized hardware)</u>

FaaS platforms only allow access to basic CPU and memory resources. Developers cannot easily use specialized hardware like GPUs or other accelerators.
Since many modern applications (especially machine learning) rely on GPUs and large memory, this limitation makes FaaS unsuitable for high-performance or hardware-accelerated workloads.

<u> Challenges for distributed computing and stateful workloads </u>

Because functions can’t directly address each other and don’t persist as stable agents, distributed systems patterns (membership, leader election, replication, consensus, transactions) become awkward and expensive.
If the only practical coordination path is through shared storage services (object store / key-value store), then fine-grained coordination becomes too slow and can become cost-prohibitive at scale.
Stateful workflows built by chaining functions via storage/queues can incur surprisingly high end-to-end latency (the paper highlights this as a real-world pain point).

### Proposed Future Directions

1. Better Code and Data Placement

Cloud systems should be able to move code closer to data instead of always moving data to code. The platform should intelligently place computation where it makes sense for performance.

2. Support for Specialized Hardware

Future systems should allow access to GPUs and other hardware accelerators. This would make serverless computing useful for machine learning and other high-performance workloads.

3. Long-Running, Addressable Services

Instead of only short-lived functions, the cloud should support persistent, addressable agents (like actors or services) that can maintain state and communicate directly. These should still scale automatically but allow more efficient distributed computation.

# Part 2: Azure Durable Functions Deep Dive

<u> Orchestration Model (Orchestrator, Activity, Client) </u>

Azure Durable Functions introduces a workflow programming model on top of basic Azure Functions. A client function starts an orchestration and can query its status. An orchestrator function defines the workflow logic (what steps run and in what order). It does not directly perform heavy work; instead, it schedules activity functions, which perform the actual computation or I/O and return results to the orchestrator (1, Microsoft Docs, Durable Functions Overview).

This differs from basic FaaS, where developers manually chain functions together using queues or storage. Durable Functions gives a built-in coordination layer.


The article criticizes FaaS for requiring developers to manually “stitch together” workflows through storage systems, leading to high latency and complexity. Durable Functions directly addresses this criticism at the developer level by providing a structured orchestration framework. 

<u> State management </u>

Durable Functions uses event sourcing to manage state. Each orchestration instance has its execution history stored in Azure Storage. When an orchestrator runs, it replays past events to rebuild its local state deterministically. This allows the orchestrator to appear stateful even though it can be unloaded and resumed at any time (2, Microsoft Docs, Code Constraints and Event Sourcing).

This replay-based model allows the system to checkpoint progress automatically after each step.


The article criticizes serverless platforms for being stateless, forcing developers to externalize all state to slow storage systems. Durable Functions addresses this by abstracting state persistence into the runtime. From the developer’s perspective, the workflow feels stateful. However, the state is still stored in external storage (tables and queues), meaning Durable Functions does not eliminate the “data shipping” architecture—it just manages it more cleanly.

<u> Execution Timeouts </u>

In regular Azure Functions (Consumption plan), execution time is limited (default ~5 minutes, max 10 minutes for non-HTTP triggers). Durable orchestrations bypass this limitation because they do not execute continuously. Instead, they checkpoint progress and resume later, allowing workflows to run for hours, days, or even longer.(1, Microsoft Docs, Durable Functions Overview)

The paper criticizes FaaS for strict execution limits (AWS Lambda’s 15-minute cap), which prevent long-running processes. Durable Functions partially addresses this by breaking workflows into smaller steps and persisting state between them. While individual activities remain time-limited, the orchestration as a whole can run indefinitely.

<u> Communication Between Functions </u>

Orchestrator and activity functions communicate through a task hub, which is implemented using Azure Storage queues and tables. The orchestrator schedules activities, and the runtime manages messaging, persistence, and retries (3, Microsoft Docs, Azure Durable Functions). Developers write code as if they are calling functions directly and wait for results, but under the hood the system uses durable storage to manage communication.

The article criticizes FaaS platforms for forcing communication through slow storage intermediaries rather than direct networking. Durable Functions does not fundamentally change this, it still uses storage-backed queues. However, it hides the complexity and adds reliability guarantees (retries, checkpoints). So while it improves developer experience and robustness, it does not eliminate the paper’s concern about storage-based communication being slower than direct, addressable services.

<u> Parallel Execution </u>

Durable Functions supports the fan-out/fan-in pattern, where an orchestrator schedules many activity functions in parallel and waits for them to complete before aggregating results. The platform automatically manages checkpoints so completed tasks are not re-run if failures occur.

The article argues that serverless works well for embarrassingly parallel tasks but struggles with complex distributed coordination. Durable Functions strengthens support for parallelism by making fan-out/fan-in patterns easy and reliable. However, it still does not provide low-latency distributed protocols (e.g., consensus, leader election) using direct communication between persistent agents. Therefore, Durable improves workflow-based parallelism but does not fully solve the deeper distributed systems limitations described in the paper.

# Part 3: Critical Evaluation

<u> Limitations that remain unresolved </u>

1. Communication Still Goes Through Storage

One of the major criticisms in the paper is not that serverless functions cannot communicate directly, but that scalable serverless architectures typically rely on intermediary services (like storage systems or queues) for coordination. Even if direct function-to-function calls are technically possible, best practices often encourage loosely coupled, event-driven communication through managed services. This can introduce additional latency compared to direct network communication between persistent services.

Azure Durable Functions improves the developer experience by hiding this complexity. Orchestrators “call” activity functions as if they were normal function calls. However, under the hood, Durable Functions still uses Azure Storage (queues and tables) to manage communication and state. That means communication still depends on storage I/O.

So even though it looks cleaner and more structured, the architecture still relies on storage as an intermediary. This means the articles concern about storage-based coordination being slower and less efficient than direct networking is only partially addressed.

2. No True Long-Running, Addressable Services 

Durable Functions enables long-running workflows through checkpointing and replay, but orchestrator functions are not continuously running processes in memory. Instead, they are unloaded and later reconstructed from stored execution history (Microsoft Learn – Durable Functions Code Constraints). This makes them logically persistent but not physically persistent services.

Additionally, orchestrators do not expose stable network endpoints or maintain open connections. While each orchestration has an instance ID, it does not behave like a long-lived, network-addressable service with hardware or data locality guarantees.

Durable Functions also does not fundamentally change Azure Functions’ hardware or placement model. It does not provide automatic GPU access or allow developers to maintain affinity to specific data or compute resources.

For these reasons, Durable Functions partially advances workflow coordination but does not fully realize the paper’s vision of long-lived, addressable compute entities with strong locality or hardware advantages.

<u> My Verdict </u>

From my perspective, Azure Durable Functions is definitely progress, but it doesn’t completely solve the deeper issues the paper talks about.

<strong>It clearly improves basic FaaS in important ways:</strong>

It allows long-running workflows through checkpointing.

It makes state management easier through replay.

It simplifies orchestration and parallel patterns like fan-out/fan-in.

So in that sense, it directly addresses some practical frustrations with first-generation serverless.

However, I don’t think it fully solves the core architectural problems described in the paper. Communication still relies on storage. There are no truly persistent, network-addressable agents. Hardware limitations and data locality concerns still exist.

Overall, I would say Durable Functions is more of an advanced workaround than a complete redesign. It makes serverless more usable and reliable, but it doesn’t fundamentally change the “data shipping” model or fully enable the kind of distributed systems innovation the authors are calling for.

# References

Azure Durable Functions

1. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview?tabs=in-process%2Cnodejs-v3%2Cv1-model&pivots=csharp

Azure Orchestration

2. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-orchestrations?tabs=csharp-inproc

Azure Task hub

3. https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-task-hubs?tabs=csharp


# AI Disclosure

I used ChatGPT to help structure sentences in a more professional way, all information was gathered from the article and references stated. AI allowed to generate finishing touches to already written information.