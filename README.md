# Building LLM Applications: Retrieval-Augmented Generation with Async Programming

This repo is made for the self-study ML/DS Course offered by the **IVV NWZ** at the **University of Münster**. It is based on [this](https://github.com/anthropics/claude-cookbooks/tree/main/capabilities/retrieval_augmented_generation) tutorial from Anthropic's Cookbook with various modifications such as:

* Using async programming through the `asyncio` library to speed up the retrieval process (the main focus of this tutorial).
* Using `pydantic` for data validation.
* Using the OpenAI API instead of Anthropic's.
* Using a more intuitive plotting function than the original one (with `seaborn`).

To make the most of the tutorial, it's advised to:
1) Follow the learning material provided for `asyncio` on the [course](https://uni-muenster.de/LearnWeb/learnweb2/course/view.php?id=80362) page, under the section **Building LLM Applications**.
2) Go through the original tutorial from Anthropic.
3) Try to implement the original tutorial with `asyncio`.
4) Refer to this repo as a working reference implementation.

For guidance on getting an API key or building LLM applications, please refer to the course material. If you have any questions or suggestions, feel free to open an issue or reach out to me directly.