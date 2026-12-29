# Susheel Gounder

I work on overload control: what a system does when more requests arrive than it can serve. Lately that
means the routers in front of AI models, where one request can run for a minute and nobody knows its cost
until it ends.

## Start here

**[shedbench](https://github.com/susheelg1197/shedbench)** tests load shedders and concurrency limiters
under spikes, slowdowns and retries. It has the code, raw results and the predictions that failed.

**[How much memory should vLLM keep free?](https://github.com/susheelg1197/shedbench/tree/main/vllm-kv-admission)**
On one T4 GPU, with vLLM's default caching on, keeping 2% free during a burst gave 3.0% more tokens per second
on long answers. On chat it gave 1.8%, too little to rule out zero. Forecasts were published before the results.
You can try your own traffic without a GPU.

## Merged work in this area

- **go-concurrency-limits**: [an option to feed Gradient2 the average latency](https://github.com/platinummonkey/go-concurrency-limits/pull/274)
  instead of the minimum, which can make it refuse healthy traffic. Released in v1.0.3.
- **failsafe-go**: [release limiter and bulkhead permits after a panic](https://github.com/failsafe-go/failsafe-go/pull/153). Released in v0.9.9.
- **Envoy Gateway**: [a local rate limit of 0 now rejects every request](https://github.com/envoyproxy/gateway/pull/11021);
  [namespace label changes now take effect](https://github.com/envoyproxy/gateway/pull/10710);
  [a retry policy with only a maximum interval no longer stops config updates](https://github.com/envoyproxy/gateway/pull/11020).
- **Apache Dubbo-Go**: [release the limiter slot when a handler panics](https://github.com/apache/dubbo-go/pull/3982);
  [keep response times under a millisecond in the adaptive limiter](https://github.com/apache/dubbo-go/pull/3984);
  [keep the graceful shutdown count right when a call panics](https://github.com/apache/dubbo-go/pull/4082).
- **OpenSearch** (documentation): [the real range of its adaptive concurrency limits](https://github.com/opensearch-project/documentation-website/pull/13657).
- **go-zero**: [keep the handler's status code when it flushes](https://github.com/zeromicro/go-zero/pull/5938).

## Under review

- vLLM Router: [one test request at a time for a recovering worker](https://github.com/vllm-project/router/pull/764)
- NVIDIA Dynamo: [the same idea for failed workers](https://github.com/ai-dynamo/dynamo/pull/21409)

## Tests of other people's work

- Envoy: [simulations of a new overload controller](https://github.com/envoyproxy/envoy/pull/47989), merged in December 2026
  (its author's work, not mine)

MS in Computer Science, Syracuse University, 2024. [ORCID](https://orcid.org/0009-0003-6562-7189)
