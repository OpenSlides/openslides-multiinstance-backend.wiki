# Identifying usable Programming Languages

With the oppertunity to delete all old code and start from scratch, a decision has to be made what programming language should be used to program the backend. We have to consider some side-notes while choosing the language for the backend.

1. The backends mainly hardware foundation will be to run in a virtualized environment and to manage that environment. Most of these environments are paid by usage of RAM and CPU, so the idle and overall usage of those parameters should have a relatively small footprint.

2. We already have knowledge in the core-teams with some programming languages, which will make it easier (faster, more secure and robust) to develop in those languages. Additionally the entry-level for other core-developers will be lower, since they are already familiar with the concepts of the language.

3. The technolgies that should be used (`kubernetes`, `helm`, `prometheus`...) are all written in one programming language. The bindings in the same programming language are naturally more recent and robust than in other programming languages.

With point 2 and 3 in mind, there are 3 programming languages to consider: `TypeScript`, `Python`, and `Go`.

## About `TypeScript`

`TypeScript` is used in the [OpenSlides](https://github.com/OpenSlides/OpenSlides)-Client.

## About `Python`

Python was used in the [openslides-multiinstance-backend](https://github.com/OpenSlides/openslides-multiinstance-backend/tree/stable/1.0) Version 1 and is used in the server-side of [OpenSlides](https://github.com/OpenSlides/OpenSlides).

## About `Go`

Go is used to program the software used in future in the backend by [kubernetes](https://github.com/kubernetes/kubernetes), [helm](https://github.com/helm/helm), [prometheus](https://github.com/prometheus/prometheus) and others in the virtualization field that will be used.