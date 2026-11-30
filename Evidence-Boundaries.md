# Evidence, Claims, and Version Boundaries

This page explains how to read the project documentation responsibly.

## Source versus independent verification

The Wiki archive mirrors documents from the T-Zero repository and adds navigation. A statement copied from a repository document is evidence that the project documents that statement; by itself it is not proof that the statement has been independently reproduced.

Use these evidence categories:

| Label | Meaning |
| --- | --- |
| **Source fact** | Directly visible in a tracked file such as `server.json`, `pyproject.toml`, `openapi.yaml`, or a source module. |
| **Test claim** | A repository test encodes the stated behavior. Run the relevant test against the revision you use. |
| **Benchmark report** | A report records measurements under its stated environment and inputs. Results may not transfer to other hardware, projects, or models. |
| **Roadmap item** | A planned or proposed item. It is not evidence that the feature shipped. |
| **Marketing statement** | A product-level claim that needs its underlying method and test conditions to be checked. |

## Performance numbers

Context savings, latency, throughput, model-quality, and cost estimates depend on project shape, language, tokenization, selected tier, hardware, runtime version, and baseline. Before using a number for planning:

1. Read the associated benchmark report.
2. Record the repository revision and package version.
3. Re-run the benchmark on representative inputs.
4. Keep raw measurements and commands.
5. Avoid describing one result as a universal guarantee.

## Security language

The repository includes local secret-scanning and privacy-oriented code, but no software can be declared "100% secure" solely from its README or test count. Review the current code, dependencies, permissions, network behavior, and deployment boundary for your threat model.

## Version matrix

The Wiki source snapshot uses the repository state available while this export was prepared. Key version references can differ:

- `pyproject.toml` and `server.json` describe the repository package version.
- The hosted Gradio Space can lag or lead the repository.
- Marketplace and package registries can publish on different schedules.
- Release notes may not exist for every package version.

Check all four sources before debugging a version-specific behavior.

## Public hosted API

The OpenAPI document targets a public Hugging Face Space. Sending source code to its endpoints transmits the submitted data to that hosted service. Do not submit confidential code or secrets. The local MCP transport is a separate interface; remote LLM providers can still receive tool output according to the user's configured client and provider.

## Primary evidence sources

- [Repository README](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/README.md)
- [Privacy policy](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/PRIVACY.md)
- [Architecture document](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/docs/ARCHITECTURE.md)
- [Benchmark reports](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/tree/main/docs)
- [Test suite](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/tree/main/tests)
- [MCP manifest](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/server.json)
- [OpenAPI spec](https://github.com/toprakahmetaydogmus/TZeroAlgorithm/blob/main/openapi.yaml)
