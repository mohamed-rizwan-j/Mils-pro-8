# Midstone 8 - Final Evaluation Candidate

This is a proposed reconciliation, not the original Phase 5 results file. It preserves all original SQL and RAG rows and substitutes only the 15 Agent rows from the isolated trace repair run.

## Method

- Model: `llama3.2:3b` using local Ollama inference.
- Test set: 45 cases from `eval/test_set.json`, with 15 cases per component.
- SQL correctness compares the assistant answer value with the expected value using the runner tolerance of 0.01.
- RAG correctness checks expected numbers, citations, and refusal behavior; groundedness checks cited documents against retrieved documents.
- Agent correctness checks required tools, minimum source count, and the local-model judge dimensions. Groundedness checks cited URLs against actual tool outputs.
- Token totals use provider-reported metadata. Local Ollama cost is USD 0.00. Latency is measured per assistant invocation; p95 uses nearest-rank ceil(0.95 * n).

## Results

Original Phase 5 scored SQL 14/15, RAG 10/15, and Agent 12/15. This candidate keeps the SQL/RAG rows unchanged and uses the repaired Agent rerun; its Agent score is also 12/15, with different case outcomes.

| part | cases | correctness | groundedness | avg_latency_ms | p95_latency_ms | total_cost_usd |
|---|---:|---:|---:|---:|---:|---:|
| sql | 15 | 93.3% | - | 4587.5 | 9572 | 0.000000 |
| rag | 15 | 66.7% | 100.0% | 10129.3 | 47741 | 0.000000 |
| agent | 15 | 80.0% | 100.0% | 85159.5 | 293349 | 0.000000 |

Overall candidate: 36/45 correct (80.0%). Token totals: 168,447 input and 26,245 output. Total cost: USD 0.000000.
Agent reconciliation: 15/15 IDs matched; 13/15 correctness values unchanged. Changed correctness: agent-09, agent-14. Original Agent average latency 97101.5 ms; repaired Agent average latency 85159.5 ms.

### Agent row-by-row comparison

| case | correct original -> repair | grounded original -> repair | latency_ms original -> repair | tokens_in original -> repair | tokens_out original -> repair | cost original -> repair | tools/sources original -> repair | judge dimensions original -> repair | repair trace verified |
|---|---|---|---:|---:|---:|---:|---:|---|---|
| agent-01 | True -> True | True -> True | 65251 -> 73047 | 6896 -> 6896 | 1570 -> 1570 | 0.0000 -> 0.0000 | 2/10 -> 2/10 | 1/1/1 -> 1/1/1 | True |
| agent-02 | True -> True | True -> True | 65351 -> 77515 | 7595 -> 7595 | 1457 -> 2098 | 0.0000 -> 0.0000 | 2/10 -> 2/10 | 1/1/1 -> 1/1/1 | True |
| agent-03 | False -> False | True -> True | 78643 -> 74931 | 8235 -> 8235 | 1863 -> 1911 | 0.0000 -> 0.0000 | 3/14 -> 3/14 | 1/0/1 -> 1/0/1 | True |
| agent-04 | False -> False | True -> True | 302045 -> 293349 | 4543 -> 4543 | 731 -> 1104 | 0.0000 -> 0.0000 | 2/10 -> 2/10 | 0/0/0 -> 0/0/0 | True |
| agent-05 | True -> True | True -> True | 88644 -> 80000 | 9938 -> 9938 | 1894 -> 1878 | 0.0000 -> 0.0000 | 3/15 -> 3/15 | 1/1/1 -> 1/1/1 | True |
| agent-06 | True -> True | True -> True | 101804 -> 101635 | 15978 -> 15944 | 1966 -> 2216 | 0.0000 -> 0.0000 | 4/13 -> 4/13 | 1/1/1 -> 1/1/1 | True |
| agent-07 | True -> True | True -> True | 84795 -> 77137 | 9464 -> 9464 | 1763 -> 1691 | 0.0000 -> 0.0000 | 3/11 -> 3/11 | 1/1/1 -> 1/1/1 | True |
| agent-08 | True -> True | True -> True | 95619 -> 86119 | 10218 -> 10218 | 1480 -> 1597 | 0.0000 -> 0.0000 | 4/14 -> 4/14 | 1/1/1 -> 1/1/1 | True |
| agent-09 | True -> False | True -> True | 97599 -> 20427 | 9579 -> 2155 | 2137 -> 322 | 0.0000 -> 0.0000 | 3/19 -> 6/18 | 1/1/1 -> 1/0/1 | True |
| agent-10 | True -> True | True -> True | 105608 -> 59574 | 14591 -> 6224 | 2129 -> 1532 | 0.0000 -> 0.0000 | 4/17 -> 2/10 | 1/1/1 -> 1/1/1 | True |
| agent-11 | True -> True | True -> True | 74130 -> 65477 | 6184 -> 6184 | 1796 -> 1785 | 0.0000 -> 0.0000 | 2/10 -> 2/10 | 1/1/1 -> 1/1/1 | True |
| agent-12 | True -> True | True -> True | 63126 -> 56843 | 6261 -> 6261 | 1415 -> 1415 | 0.0000 -> 0.0000 | 2/9 -> 2/9 | 1/1/1 -> 1/1/1 | True |
| agent-13 | True -> True | True -> True | 82357 -> 78263 | 10408 -> 10408 | 1474 -> 1600 | 0.0000 -> 0.0000 | 3/16 -> 3/16 | 1/1/1 -> 1/1/1 | True |
| agent-14 | False -> True | True -> True | 65891 -> 69236 | 11110 -> 9877 | 410 -> 1429 | 0.0000 -> 0.0000 | 4/16 -> 3/17 | 1/0/1 -> 1/1/1 | True |
| agent-15 | True -> True | True -> True | 85659 -> 63840 | 6218 -> 6218 | 1705 -> 1708 | 0.0000 -> 0.0000 | 2/10 -> 2/10 | 1/1/1 -> 1/1/1 | True |

## Failures

- `sql-13` SQL: expected 'Colombo Spice Gourmet (Pvt) Ltd'; actual answer value 'C123'. Generated SQL differs from gold SQL, indicating a SQL generation/result-field error.
- `rag-02` RAG: missing numbers 21.
- `rag-06` RAG: missing numbers 26; missing citations Leave_Policy.pdf; refusal behavior mismatched.
- `rag-11` RAG: missing numbers 21.
- `rag-12` RAG: missing numbers 45; missing citations Customer_Credit_Policy.pdf.
- `rag-15` RAG: missing numbers 3, 2000; missing citations Code_of_Conduct.md, Remote_Work_Policy.md.
- `agent-03` Agent: judge marked complete unsuccessful; required tools missing: 0; sources: 14/2 minimum.
- `agent-04` Agent: judge marked relevant, complete, factually_supported unsuccessful; required tools missing: 0; sources: 10/2 minimum.
- `agent-09` Agent: judge marked complete unsuccessful; required tools missing: 0; sources: 18/2 minimum.

## Langfuse tracing

- Candidate contains 45/45 verified trace IDs, all unique.
- Repaired Agent run: 15/15 IDs were read back from Langfuse with matching case/component metadata.
- Metadata-only Agent trace checks confirmed one matching closed root per case, generation observations in every case trace, tool observation counts matching recorded calls, latency metadata matching the result rows, and observation timestamps within each root span.
- No prompts, responses, documents, or raw trace content were fetched for this reconciliation.

## Callback isolation fix

The runner now creates a fresh Langfuse CallbackHandler and callback-bound model clone inside each Agent case root, then restores the base model in a finally block. This removes the reused first-case trace context. The regression suite exercised three sequential cases, including a failure followed by a successful case.

## Remaining completeness limitations

- SQL-10: Cloud metadata shows a matching closed root and four ended observations (two generations and two spans); latency metadata matches. Content fields were not requested, so the content-completeness flag remains false.
- RAG-14: Cloud metadata shows a matching closed root and three ended observations (generation, retriever, span); latency metadata matches. Content fields were not requested, so the content-completeness flag remains false.
- Repaired Agent rows retain unconfirmed content flags for: agent-04, agent-05, agent-07, agent-15. Trace IDs and observation metadata are verified, but no raw content verification is claimed.
- The historical SQL-01 result was replaced in Phase 5 and is not reconstructed here. The separate smoke verification file remains preserved.

## Conclusion

The candidate reconciles the original SQL/RAG evaluation with the isolated Agent rerun without modifying the source results or report. It has 45 unique cases and 45 unique trace IDs, but evaluation_complete remains false because content completeness is not established for the listed rows. This candidate should not be presented as a fully complete evaluation until those limitations are resolved with acceptable evidence.
