About the time that ChatGPT hit the scene in December 2022, a new technique for turning documentation of any kind into a conversational agent, capable of answering an endless stream of questions without ever tiring.

This use case turned out to be very popular as a way to get started with this latest technology phenomenon. So, how does it work?

I started with the tutorial here, showing how to implement a local RAG setup without any external API dependencies. Perfect for training on private data!

[Running Llama 2 on CPU Inference Locally for Document Q&A](https://towardsdatascience.com/running-llama-2-on-cpu-inference-for-document-q-a-3d636037a3d8)

As the tutorial explains, LLMs are capable of processing queries that have a list of embeddings, as well as a text prompt. 

But one thing still confuses me - what format does langchain use to "stuff" the prompt with embeddings? A topic for another post, when I figure it out.