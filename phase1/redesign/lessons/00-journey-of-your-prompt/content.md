# 00 — The journey of your prompt

**Status:** lesson draft. **Prerequisites:** none. **Lab model:** Qwen3-0.6B.

You type *"What is the capital of France?"* into a chat window, press Enter, and a moment later the words *"The capital of France is Paris."* appear. It feels like a single act, but your sentence has been through a lot in that moment. It has been packed into JSON, rendered by a template, cut into tokens and queued behind other people's requests. Its keys and values have been written into GPU memory, and the reply has been generated one token at a time and turned back into text. This lesson follows that one prompt through vLLM, from the keyboard and back again.

## Objective

- Name the processes a vLLM server runs (API Server, Engine Core, GPU Worker), say which one owns each responsibility, and work out how many there are for a given deployment.
- Follow one chat request through every change of form: JSON → prompt text → token IDs → scheduled work → sampled token IDs → text.
- See why generation is a loop of small steps and not one big computation. Later lessons on KV cache and scheduling build on that idea.

## Outline

1. Process map: what is running?
2. The user request: JSON on the wire
3. API Server: chat template and tokenizer
4. Engine Core: scheduler and KV cache manager
5. GPU Worker: forward pass and sampling
6. Decode loop and finish
7. Lab walkthrough
8. Lesson quiz

## Pre-assessment

Answer these before you read on. Getting them wrong is fine. The point is to find out what you assume.

**P1. When the server receives your chat message, what does the model compute on directly?**

- A. The raw JSON object sent by the client
- B. The UTF-8 characters of your message
- C. Integer token IDs from a fixed vocabulary
- D. The words of your message, one per step

**P2. How does the server produce a sentence of eight tokens?**

- A. One forward pass that outputs all eight tokens
- B. Eight steps that each produce one more token
- C. Two passes: one for words, one for punctuation
- D. One pass per word, with tokens grouped by word

<details><summary>Answers</summary>

P1: **C**. JSON and text are forms the request takes on the way in. The model only ever sees integer IDs, which it looks up as embedding vectors. P2: **B**. Generation is autoregressive: every new token depends on all the tokens before it, including the ones just generated.

</details>

---

## The one diagram

This lesson keeps coming back to one picture: a request going through three boxes and back. The example data on each arrow is the real form of our prompt at that point.

```mermaid
flowchart TB
    C["Chat client<br/>(your app)"]
    A["API Server process<br/>chat template, tokenizer,<br/>detokenizer, HTTP stream"]
    E["Engine Core process<br/>scheduler, KV cache manager"]
    W["GPU Worker<br/>model runner: forward pass + sampling"]

    C -- "HTTP + JSON<br/>messages: What is the capital of France?" --> A
    A -- "reply text<br/>The capital of France is Paris." --> C
    A -- "ZMQ: token IDs<br/>151644, 8948, 198, ..." --> E
    E -- "ZMQ: new token IDs<br/>785, 6722, ..." --> A
    E -- "this step: request A, 30 tokens,<br/>KV blocks 0 and 1" --> W
    W -- "sampled token ID<br/>785" --> E
```

Every section below opens one box. When you get lost, come back to this picture.

---

## 1. Process map: what is running?

Before we follow the request, we need to know who is waiting for it. A running vLLM server is not one program doing everything. It is a small group of processes, and each one owns a different responsibility. The vLLM architecture overview sums them up in its (more [detail](https://docs.vllm.ai/en/latest/design/arch_overview/#process-count-summary)):

![vLLM Architecture](https://docs.vllm.ai/en/latest/assets/design/arch_overview/v1_process_architecture_tp4.png)

| Process | Count | Responsibility |
|---|---|---|
| API Server | A (default 1; defaults to DP when data-parallel) | HTTP, chat template, tokenization, detokenization, streaming |
| Engine Core | 1 per data-parallel rank (DP) | Scheduler, KV cache manager, drives the workers |
| GPU Worker | 1 per GPU: N = DP × PP × TP | Loads weights, runs the forward pass and sampling |

Why split the work this way? Each process does a different kind of work. The API Server does CPU work that blocks often: parsing JSON, rendering templates, tokenizing, writing to sockets. The Engine Core runs a tight loop that decides what the GPU does next. If the two shared a process, a slow tokenizer could hold up the GPU. Putting them in separate processes lets each keep its own pace. They talk over **ZMQ sockets**.

The table counts *roles*. In our single-GPU lab setup (Qwen3-0.6B) there is one of each role: one API Server, one Engine Core, one Worker. On the default single-GPU configuration, vLLM uses a uniprocess executor (`distributed_executor_backend="uni"`), and the Worker runs inside the Engine Core process. So you will see two OS processes, but there are still three roles. With `-tp=2` or more, each worker gets its own process, as the table shows.

**Section check**

**1.1 Why does vLLM run the API Server and the Engine Core as separate processes?**

- A. So slow CPU work like tokenizing never holds up the GPU loop
- B. So each process can load its own private copy of the weights
- C. So the API Server can run the forward pass when GPUs are busy
- D. So the Engine Core can serve HTTP requests without a network

<details><summary>Answer</summary>

**A**. The API Server does blocking CPU work: parsing JSON, rendering templates, tokenizing, writing to sockets. The Engine Core runs a tight loop that decides what the GPU does next. Separate processes let each keep its own pace, and they talk over ZMQ. Neither process loads model weights; the Worker does, and only the Worker runs the forward pass.

</details>

---

## 2. The user request: JSON on the wire

The journey starts in a chat client, which could be a web UI, a mobile app or a few lines of Python:

```
┌─────────────────────────────────────────────┐
│  Chat                                       │
│                                             │
│                You: What is the capital of  │
│                     France?                 │
│                                             │
│  ┌───────────────────────────────┐ [Send]   │
│  │ type a message...             │          │
│  └───────────────────────────────┘          │
└─────────────────────────────────────────────┘
```

When you press **Send**, the client builds an HTTP request to the server's OpenAI-compatible endpoint, `/v1/chat/completions`. The body is JSON: a list of *messages*, each with a role, plus sampling parameters:

```json
{
  "model": "Qwen/Qwen3-0.6B",
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user",   "content": "What is the capital of France?"}
  ],
  "max_tokens": 64,
  "stream": true,
  "chat_template_kwargs": {"enable_thinking": false}
}
```

The client sends the conversation as *structured messages*. It does **not** glue the system prompt and the user prompt into one string. Each model family wants its conversation laid out in its own format, with its own special markers, and only the server knows which model it is serving. Turning messages into a string is therefore the server's job, which brings us to the first box. (We turn off Qwen3's "thinking" mode only to keep the example short.)

**Section check**

**2.1 Who decides how the system and user messages are combined into one prompt?**

- A. The client, before it sends the HTTP request
- B. The API Server, using the model's chat template
- C. The Engine Core, while it schedules the request
- D. The GPU Worker, during the first forward pass

<details><summary>Answer</summary>

**B**. The client sends a `messages` array. The API Server renders it with the chat template that belongs to the model it is serving.

</details>

---

## 3. API Server: chat template and tokenizer

The API Server parses the JSON, checks it, and then changes the request's form twice.

**First change: messages → prompt text.** The server applies the model's **chat template**, a small Jinja program shipped with the checkpoint in [tokenizer_config.json](https://huggingface.co/Qwen/Qwen3-0.6B/blob/main/tokenizer_config.json). Qwen3 marks each turn with `<|im_start|>role` and `<|im_end|>`, and ends with an open assistant turn for the model to fill in. Here is our request after rendering:

```
<|im_start|>system
You are a helpful assistant.<|im_end|>
<|im_start|>user
What is the capital of France?<|im_end|>
<|im_start|>assistant
<think>

</think>

```

**Second change: text → token IDs.** The **tokenizer** cuts the text into tokens and maps each token to an integer ID. Tokens are not words. Qwen uses byte-level BPE, which learns frequent subword pieces from data. A common word is usually one token, and a rare word may be split into several. A leading space belongs to the token that follows it, shown as `Ġ` in the vocabulary file. The `<|...|>` markers are *special tokens* and always map to a single ID. The whole mapping is in [Qwen3-0.6B's tokenizer.json](https://huggingface.co/Qwen/Qwen3-0.6B/blob/main/tokenizer.json). Here are ten tokens from our prompt, with their IDs taken from that vocabulary:

| # | Text piece | Token (as stored) | Token ID |
|---|---|---|---|
| 1 | `<\|im_start\|>` | `<\|im_start\|>` | 151644 |
| 2 | `user` | `user` | 872 |
| 3 | newline | `Ċ` | 198 |
| 4 | `What` | `What` | 3838 |
| 5 | ` is` | `Ġis` | 374 |
| 6 | ` the` | `Ġthe` | 279 |
| 7 | ` capital` | `Ġcapital` | 6722 |
| 8 | ` of` | `Ġof` | 315 |
| 9 | ` France` | `ĠFrance` | 9625 |
| 10 | `?` | `?` | 30 |

As JSON, which is how you will see it in logs and in the labs:

```json
{"<|im_start|>": 151644, "user": 872, "\n": 198, "What": 3838, " is": 374,
 " the": 279, " capital": 6722, " of": 315, " France": 9625, "?": 30}
```

The whole rendered prompt comes to **30 tokens**. Note that `What` (3838) and ` the` (279) are different tokens from `what` or `The`. Capitals and leading spaces matter. A token ID is only an index into a table. Nearby numbers do not mean nearby meanings.

The API Server now sends the 30 IDs, with the sampling parameters and a request ID, over ZMQ to the Engine Core. The API Server's work is done until results come back.

**Section check**

**3.1 Why does ` France` (with a leading space) get a different ID from `France`?**

- A. The tokenizer stores the leading space inside the token
- B. The chat template adds a marker before every capital word
- C. IDs are assigned randomly each time the server is started
- D. The API Server strips spaces and records them separately

<details><summary>Answer</summary>

**A**. Byte-level BPE keeps the space as part of the token (`ĠFrance`, 9625), so ` France` and `France` are different entries in the vocabulary.

</details>

---

## 4. Engine Core: scheduler and KV cache manager

The Engine Core is where requests wait their turn. Your prompt is rarely the only one on the server, and the GPU has a fixed amount of memory to share among them all. The Engine Core runs a busy loop. At every iteration (a *step*), its **scheduler** decides which requests run and how many of their tokens go into the step. Its **KV cache manager** decides where each request's attention keys and values will live in GPU memory.

A new request goes into the **waiting queue**. At each step the scheduler fills a token budget (`max_num_batched_tokens`, and at most `max_num_seqs` requests). Requests that are already running get budget first. Then waiting requests are admitted in order (FCFS, the default policy), as long as two conditions hold. The budget must have room, and the KV cache manager must be able to allocate enough KV cache **blocks** for the request's tokens. An admitted request moves to the **running queue**.

```mermaid
flowchart LR
    subgraph before["step t"]
        W1["waiting: A (30 tokens)"]
        R1["running: B, C<br/>free KV blocks: 7"]
    end
    subgraph after["step t+1"]
        W2["waiting: empty"]
        R2["running: B, C, A<br/>free KV blocks: 5"]
    end
    W1 -- "admit A<br/>(A gets blocks 0 and 1)" --> R2
    R1 -- "keep running" --> R2
```

Using 16-token blocks, our 30-token prompt needs two blocks. It will need a third when it reaches its 33rd token. If memory runs out later, the scheduler **preempts** a running request: it frees that request's blocks and puts it back in the waiting queue, and the request's KV is recomputed when it is readmitted. vLLM does not swap the blocks out to CPU memory. Lessons 06–08 cover blocks, budgets and preemption in detail.

Once the step's work is decided, the Engine Core hands it to the GPU Worker through the executor. The instruction is the scheduled requests, their tokens, and the KV blocks they own.

**Section check**

**4.1 What must be true before a waiting request moves to the running queue?**

- A. The API Server has finished streaming the previous reply
- B. The GPU Worker reports that its utilization is below 50%
- C. The step has token budget left and KV blocks can be allocated
- D. Every running request has finished and released its memory

<details><summary>Answer</summary>

**C**. Admission depends on the step's token budget and on the KV cache manager finding enough free blocks. It does not wait for other requests to finish. That is how batching stays continuous.

</details>

---

## 5. GPU Worker: forward pass and sampling

The GPU Worker holds the model weights. Its **model runner** turns the scheduled step into input tensors and runs the model forward.

On our request's first step, all 30 prompt tokens go through the model in one pass. This is **prefill**. Along the way, each layer writes the keys and values for every prompt token into the request's KV blocks. The model produces a vector of scores (*logits*) over the whole vocabulary, about 151,000 entries for Qwen3, for the position after the last token. The **sampler** turns those scores into one chosen token ID, using the request's temperature, top-p and so on.

```mermaid
flowchart TB
    I["input IDs: 151644, 8948, ..., 271<br/>(30 tokens)"]
    P["prefill: embeddings, then 28 transformer layers"]
    L["logits: 151,936 scores"]
    S["sampler"]
    T["token ID 785<br/>(The)"]
    I --> P --> L --> S --> T
```

On every later step, the request contributes only its **one newest token**. This is **decode**. The keys and values of everything before it are already in the KV cache, so the model does not recompute them.

The Worker returns the sampled **token ID**, here 785, to the Engine Core. It does not produce text. Text is the API Server's concern, at the far end of the journey.

**Section check**

**5.1 Why does a decode step process one token per request and not the whole sequence?**

- A. Earlier tokens' keys and values are already in the KV cache
- B. The sampler can only score a single token for each request
- C. The tokenizer splits the reply into separate one-token jobs
- D. The GPU Worker discards the prompt after the prefill step

<details><summary>Answer</summary>

**A**. Prefill stored the keys and values of the prompt (and later of every generated token), so each new step only needs to process the newest token.

</details>

---

## 6. Decode loop and finish

We now have one token, and a reply needs many. The Engine Core appends 785 to the request and checks whether the request is finished. If not, the request stays in the running queue, and the next step feeds 785 back in to produce the following token. At the same time, the Engine Core sends the new token ID over ZMQ to the API Server. The loop goes round, one token per step:

```mermaid
flowchart TB
    S1["step 1, prefill<br/>input: 30 prompt tokens"]
    S2["step 2, decode<br/>input: 785"]
    S3["step 3, decode<br/>input: 6722"]
    S4["step 4, decode<br/>input: 315"]
    S5["step 5, decode<br/>input: 9625"]
    S6["step 6, decode<br/>input: 374"]
    S7["step 7, decode<br/>input: 12095"]
    S8["step 8, decode<br/>input: 13"]
    F["finish: stop token reached<br/>Engine Core frees the KV blocks"]
    S1 -- "785 (The)" --> S2
    S2 -- "6722 ( capital)" --> S3
    S3 -- "315 ( of)" --> S4
    S4 -- "9625 ( France)" --> S5
    S5 -- "374 ( is)" --> S6
    S6 -- "12095 ( Paris)" --> S7
    S7 -- "13 (.)" --> S8
    S8 -- "151645 (end-of-turn token)" --> F
```

(Sampling is random, so a real run may word the answer differently. The token IDs shown are the real vocabulary entries for this text.)

**When does it stop?** Three conditions end a request, and they are checked in two different places:

- **End-of-sequence token.** The model emits a stop token. For Qwen3 that is `<|im_end|>` (151645). The Engine Core checks this after each step.
- **`max_tokens` or the model's maximum length is reached.** This is also checked by the Engine Core.
- **A stop string appears in the text.** Only the API Server sees text, so it detects stop strings itself and tells the Engine Core to abort the request.

When a request finishes, the Engine Core removes it from the running queue and **frees its KV cache blocks** so that waiting requests can use them.

Meanwhile, the API Server has been **detokenizing**, turning each new token ID back into text and appending it to the reply. With `"stream": true` it sends each new piece to the client as a server-sent event as soon as it arrives:

```
data: {"choices":[{"delta":{"content":"The"}}], ...}
data: {"choices":[{"delta":{"content":" capital"}}], ...}
...
data: {"choices":[{"delta":{},"finish_reason":"stop"}], ...}
data: [DONE]
```

With `"stream": false`, it waits until the request finishes and returns the whole text in one JSON response. In both cases, your chat window shows the answer:

```
┌─────────────────────────────────────────────┐
│  Chat                                       │
│                You: What is the capital of  │
│                     France?                 │
│  Assistant: The capital of France is Paris. │
└─────────────────────────────────────────────┘
```

**Section check**

**6.1 Which process detects that the reply contains a user-supplied stop string?**

- A. The GPU Worker, because it sees each sampled token first
- B. The Engine Core, by comparing token IDs with the stop list
- C. The API Server, because only it turns token IDs into text
- D. The chat client, which cuts the text after it is received

<details><summary>Answer</summary>

**C**. A stop string is text, and only the API Server detokenizes. It ends the request on its side and asks the Engine Core to abort the request, which frees the KV blocks.

</details>

---

## 7. Lab walkthrough

You do not need a GPU or vLLM for this lab. It runs a tiny transformer with random weights on the CPU, so you can watch one step of the journey, the forward pass, in detail:

```bash
cd phase1/redesign
python -m labs.naive_transformer
```

Read the JSON output with sections 5 and 6 in mind:

- `ids` has shape `[batch, tokens]`. These are the integer inputs the Worker receives.
- `embedding` has shape `[batch, tokens, hidden]`. Each ID has been looked up as a vector.
- The per-layer `q`, `k` and `attention_scores` shapes show attention running over the tokens.
- The final logits are scores over the vocabulary, the thing the sampler picks from.
- The lab also checks that a **cached** continuation (decode with stored keys and values) matches a full recomputation. That is the promise the KV cache makes.

The weights are random, so the generated IDs mean nothing. The point is to watch how the data changes form. Lesson 03 walks through the calculations.

**Optional, with a GPU and vLLM installed:** start a real server and count its processes:

```bash
vllm serve Qwen/Qwen3-0.6B
# in a second terminal
curl http://localhost:8000/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"Qwen/Qwen3-0.6B","messages":[{"role":"user","content":"What is the capital of France?"}],"chat_template_kwargs":{"enable_thinking":false}}'
ps aux | grep -i -E "vllm|EngineCore|Worker" | grep -v grep
```

Look for the API Server (your `vllm serve` command) and a process titled `EngineCore`. On one GPU, the Worker runs inside the Engine Core process, as section 1 explained. Restart with `-tp=2` on two GPUs and look for separate `Worker` processes.

---

## 8. Lesson quiz

**Q1. Which sequence correctly orders the forms our prompt takes on the way in?**

- A. JSON messages → prompt text → token IDs → scheduled work
- B. JSON messages → token IDs → prompt text → scheduled work
- C. Prompt text → JSON messages → scheduled work → token IDs
- D. Token IDs → JSON messages → prompt text → scheduled work

**Q2. Which process owns the scheduler and the KV cache manager?**

- A. The API Server, because it receives every request first
- B. The Engine Core, because it decides what runs each step
- C. The GPU Worker, because the KV cache lives in GPU memory
- D. The chat client, because it knows how long the prompt is

**Q3. A long prompt is waiting, and the KV cache has no free blocks. What happens?**

- A. It waits, or the scheduler preempts a running request
- B. The GPU Worker streams its KV blocks out to CPU memory
- C. The API Server rejects the request with an HTTP error
- D. The tokenizer truncates the prompt until blocks are free

**Q4. Your 30-token prompt produces an 8-token reply. How many steps does the request take?**

- A. 1 step: prefill handles the prompt and the whole reply
- B. 8 steps: 1 prefill step and 7 decode steps after it
- C. 30 steps: one forward pass for each of the prompt tokens
- D. 38 steps: one for every prompt and every reply token

<details><summary>Answers</summary>

- **Q1: A.** The client sends JSON messages. The API Server renders them with the chat template, then tokenizes the text into token IDs. The Engine Core then schedules those IDs as work for the Worker.
- **Q2: B.** The scheduler and the KV cache manager both live in the Engine Core. The Worker holds the memory and does the computation, but the Engine Core decides which requests run each step and which KV blocks they own.
- **Q3: A.** It stays in the waiting queue until blocks are free. If running requests need memory, the scheduler can preempt one (free its blocks and recompute later). vLLM does not swap the blocks to CPU memory.
- **Q4: B.** Prefill processes the 30 prompt tokens and samples the first reply token. Each of the remaining 7 reply tokens takes one decode step.

</details>

## Reading

- [R25: vLLM Architecture Overview](../redesign/REFERENCES.md) (see "Process Count Summary").
- [R11: Chat templates](../redesign/REFERENCES.md); [R12–R13: Qwen3-0.6B model card and config](../redesign/REFERENCES.md).
- Next: lesson 02 opens the tokenizer and chat template; lessons 06–08 open the KV cache and scheduler.
