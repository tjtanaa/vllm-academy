# Name
00-journey-of-your-prompt

# Overall

This lesson introduces a student to what happens after a user types a prompt into a chat. The client sends the request as a JSON object over HTTP to the vLLM **API Server** process, which applies the chat template and tokenizes the prompt. The token IDs are handed to the **Engine Core** process, whose scheduler decides when the request runs and whose KV cache manager allocates KV cache blocks for it. The **GPU Worker** process runs the forward pass and samples the next token ID. Engine Core repeats this step by step until the request finishes. Token IDs flow back to the API Server, which detokenizes them into text and returns it to the user as an HTTP response (streamed token by token, or as a whole text).

# Outline

- Process map (what is running?)
    Before following a request, show which processes exist. From the vLLM architecture overview ("Process Count Summary"):

    | Process | Count | Role |
    |---|---|---|
    | API Server | A (default 1) | HTTP, chat template, tokenization, detokenization, streaming |
    | Engine Core | 1 per data-parallel rank (DP) | Scheduler, KV cache manager, coordinates workers |
    | GPU Worker | 1 per GPU (N = DP x PP x TP) | Loads weights, runs forward pass and sampling |
    | DP Coordinator | 1 only if DP > 1 | Load balancing across DP ranks |

    Total = A + DP + N (+1 if DP > 1). Our lab model Qwen3-0.6B on one GPU: 1 + 1 + 1 = **3 processes**. For reference, `vllm serve -tp=4` gives 1 + 1 + 4 = 6 processes. API Server and Engine Core communicate over ZMQ sockets.
- User Request (JSON)
    The user types a prompt into a chat UI or API client. The client builds an HTTP request whose JSON body contains a `messages` array (for example a system message and a user message) and sampling parameters, then sends it over the network to the API Server process. The client does **not** merge the messages into one prompt string; that is the server's job (next step).
- API Server: chat template & tokenizer
    The API Server extracts the JSON and applies the model's **chat template** to turn `messages` into a single prompt string. Then it **tokenizes** the string. A tokenizer splits text into subword tokens (BPE for Qwen) and maps each to a token ID using the model's vocabulary. For example, Qwen3-0.6B has its vocabulary in https://huggingface.co/Qwen/Qwen3-0.6B/blob/main/tokenizer.json. Demonstrate the token mapping (JSON) with 10 token examples. The token IDs are then sent to Engine Core for scheduling and KV cache allocation.
- Engine Core: scheduler & KV cache manager
    The scheduler puts the new request in the **waiting queue**. At every step, it fills a token budget (`max_num_batched_tokens`, `max_num_seqs`) with requests, and it moves a waiting request to the **running queue** when the KV cache manager can allocate enough KV cache blocks for it. The default policy is FCFS. If KV cache runs out later, a running request can be preempted and recomputed. Engine Core then asks the GPU Worker to execute the scheduled step.
- GPU Worker: forward pass & sampling
    The worker's model runner takes the scheduled tokens through the model. The first step over the whole prompt is **prefill**. Later steps process one new token per request (**decode**). The worker samples the next token **ID** and returns it to Engine Core. The worker does not produce text.
- Decode loop & finish
    Engine Core updates the request with the new token, schedules it again, and sends the new token ID to the API Server. This repeats one token per step. The request finishes when the model emits the end-of-sequence token, or `max_tokens` or a stop string is reached. Engine Core then frees its KV cache blocks. The API Server **detokenizes** the token IDs back to text (token ID -> text), appends it to the output, and sends the HTTP response to the user: incrementally if `stream=true`, or one whole text otherwise.

# Lab Walkthrough
Run and observe
```cli
python -m labs.naive_transformer
```
(Run from `phase1/redesign/`. This lab is a toy transformer; it shows the forward pass and next-token loop, not the multi-process flow.)
