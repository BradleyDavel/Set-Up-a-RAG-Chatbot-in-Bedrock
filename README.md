![AWS](https://img.shields.io/badge/AWS-Bedrock-orange?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![OpenSearch](https://img.shields.io/badge/Amazon%20OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![Llama 3](https://img.shields.io/badge/Llama%203.1%20%7C%203.3-ff69b4?style=for-the-badge&logo=meta&logoColor=white)
![Titan Embeddings](https://img.shields.io/badge/Titan%20Text%20Embeddings-v2-blueviolet?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-Retrieval%20Augmented%20Generation-2ea44f?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Chatbot-lightgrey?style=for-the-badge&logo=openai&logoColor=black)

<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up a RAG Chatbot in Bedrock

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-rag-bedrock)

**Author:** Bradley Davel  
**Email:** bradley.davel@outlook.com

---

## Set Up a RAG Chatbot in Bedrock

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-bedrock_d5e8f1g2)

---

## Introducing Today's Project!

RAG (Retrieval Augmented Generation) is an AI technique that lets you take an AI model's brain (i.e. their ability to turn data into a human-like response) and give it your own documents to train on. Now, your AI chatbot becomes an in-house expert on your documents and information!

Here’s how I’ll demonstrate RAG in action:

Steps 1–3: I’ll build a Knowledge Base in Amazon Bedrock.

Step 4: I’ll select the best AI models to power the chatbot.

Step 5: I’ll sync my documents from S3 into the Knowledge Base.

Step 6: Finally, I’ll connect the Knowledge Base to the AI model so Bedrock can generate a working chatbot—which I’ll then test.

### Tools and concepts

Services I used were Amazon S3, Amazon Bedrock, and Amazon OpenSearch. S3 was my storage layer for documents, Bedrock provided the AI models and Knowledge Base integration, and OpenSearch handled the vector store for semantic search.

Key concepts I learnt include Retrieval-Augmented Generation (RAG), embeddings, and vector databases. I also gained hands-on experience in model selection, understanding the difference between on-demand vs pre-provisioned inference, and how to improve chatbot accuracy by adjusting source chunks and using a custo

### Project reflection

This project took me approximately 6–7 hours spread across two days. The most challenging part was troubleshooting model inference errors (when Llama 3.1 8B wouldn’t run on-demand) and learning how to properly sync and structure my Knowledge Base with S3.

It was most rewarding to see the chatbot finally generate accurate, skill-focused responses that tied back to the AWS services and AI concepts I had learned in my projects. That proved I wasn’t just building a chatbot—I was creating a tool that reinforced my own cloud and AI learning journey.

I chose to do this project today because I wanted to strengthen my hands-on skills with Amazon Bedrock and Retrieval-Augmented Generation (RAG). I’ve already completed multiple AWS and AI projects, and this one gave me the chance to connect them together into a practical use case—building a chatbot that can act as an expert on my own work.

It also allowed me to reinforce key AWS services like S3, Bedrock, and OpenSearch, while practicing how to tune AI models with embeddings, prompts, and vector search. By completing this project, I not only built a working solution but also deepened my understanding of cloud AI workflows that are directly valuable for DevOps and Cloud Security roles.

---

## Understanding Amazon Bedrock

I like to think of Amazon Bedrock as an AI model marketplace. It brings together top models from companies like OpenAI, Anthropic, and Meta—all in one place.

Normally, developers have to juggle signing up for different AI services, keeping track of multiple API keys, learning different APIs, and even managing their own servers to run the models. With Bedrock, all of that complexity is removed. I can test, choose, and integrate models directly from a single console, and then use them in my applications for tasks like answering questions or analyzing text.

What makes Bedrock even more powerful is that I can train these models on my own data using Retrieval Augmented Generation (RAG). This lets me create a custom chatbot that doesn’t just give generic answers—it actually understands and responds based on my information. That’s exactly what I’ll be building in this project.

My Knowledge Base is connected to Amazon S3 because S3 is the most reliable and scalable way to store documents in AWS. It acts as a central, secure bucket where I can upload all of my files—PDFs, text documents, CSVs, or logs—and Bedrock can then sync directly with that data.

By connecting the Knowledge Base to S3, I don’t need to manually re-upload or copy files. Any updates I make in my S3 bucket can be pulled into Bedrock automatically, ensuring my chatbot always has the latest information to work with.

In this step, I uploaded my project documents into an Amazon S3 bucket. These files include tutorials, AI workflows, Kubernetes deployments, GuardDuty threat detection, and more—all of which will form the Knowledge Base for my chatbot.

I made sure my S3 bucket is in the same AWS region as my Knowledge Base. This is important because it reduces latency, avoids unnecessary cross-region data transfer costs, and ensures smooth syncing between Bedrock and S3. By keeping them aligned in the same region, my chatbot can access and process the documents quickly and efficiently.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-bedrock_b5c8d1e2)

---

## My Knowledge Base Setup

My Knowledge Base uses a vector store, which means all of my documents are converted into embeddings (numerical vectors). Instead of matching keywords, the system can understand the context and meaning of my queries and find the most relevant information across my files.

When I query my Knowledge Base, Amazon OpenSearch will perform a semantic search against these vectors. This allows it to retrieve the most contextually similar chunks of text, which are then passed to the AI model. The result is that my chatbot doesn’t just search for exact words—it understands intent and provides smarter, more accurate answers.

Embeddings are numerical representations of text that capture the meaning and context of words, sentences, or documents. They allow the AI to understand how pieces of text relate to each other—for example, recognizing that “server” and “compute instance” are closely related concepts even if the wording is different.

The embeddings model I’m using is Titan Text Embeddings v2 because it’s optimized for semantic search and retrieval tasks in Bedrock. This means my Knowledge Base documents are converted into highly accurate vector representations, making it easier for the chatbot to find and return the most relevant information when answering questions.

Chunking breaks a large text into smaller, manageable paragraphs. AI models have a limit on the amount of text they can process at once, so chunking your documents helps the chatbot process information in your Knowledge Base efficiently.

By default, your documents will be chunked into 300 tokens, which is like 300 words or punctuation marks.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-bedrock_p9r2s5t8)

---

## AI Models

AI models are important for my chatbot because they give it the ability to understand natural language, interpret queries, and generate human-like responses. The Knowledge Base provides the raw information, but it’s the AI model that turns that data into clear, conversational answers.

Without AI models, my chatbot would only function as a simple keyword search tool. It could retrieve documents, but it wouldn’t be able to explain, summarize, or adapt responses to the way a user asks a question. In other words, the chatbot wouldn’t feel intelligent—it would just return raw text snippets.

To get access to AI models in Amazon Bedrock, I first had to enable the models I wanted to use in my AWS account. Bedrock doesn’t automatically grant access to every model; instead, I had to go into the Model Access settings and explicitly request the ones I needed for my project.

AWS requires this explicit access because each model comes from a different provider (like Anthropic, Meta, or Amazon) and may have its own usage terms, costs, and compliance requirements. By turning on only the models I plan to use, AWS ensures that I’m aware of the pricing and permissions tied to them, while also keeping my environment secure and controlled.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-bedrock_model-access-proof)

---

## Syncing the Knowledge Base

Even though I already connected my S3 bucket when creating the Knowledge Base, I still need to sync because the connection only tells Bedrock where my documents are stored. The sync step is what actually ingests the files, converts them into embeddings, and stores them in the vector database.

Without syncing, Bedrock wouldn’t have processed my documents yet—so the chatbot wouldn’t be able to search or answer questions based on them. Syncing ensures my Knowledge Base is up to date and ready to respond.

The sync process involves three steps:

1. Scanning the Data Source – Bedrock looks inside my connected S3 bucket to detect and list all the available documents.

2. Generating Embeddings – Each document is broken into chunks and converted into embeddings using the Titan Text Embeddings v2 model. This transforms my raw text into numerical vectors that capture meaning and context.

3. Storing in the Vector Database – The embeddings are saved in my OpenSearch vector store, making them ready for semantic search and retrieval whenever I query the Knowledge Base.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-bedrock_sync-screenshot)

---

## Testing My Chatbot

I initially tried to test my chatbot using Llama 3.1 8B as the AI model, but I ran into an error saying “Sorry, I am unable to assist you with this request.” I had to switch to Llama 3.3 70B because the issue was related to how inference is handled in Bedrock.

💡 This error means that Llama 3.1 8B doesn’t support on-demand inference.

-On-demand inference – The model only starts up when I need it. It’s cost-effective for testing or occasional use, but can be slower to spin up.

-Pre-provisioned inference – The model is always running and ready. This provides fast and consistent responses but costs more since resources are dedicated 24/7.

Older or more resource-heavy models, like Llama 3.1 8B, usually require pre-provisioned inference to run efficiently. Newer models, like Llama 3.3 70B, can support on-demand inference, which makes them more practical for my project since I don’t need to keep the model running at all times.

When I asked my chatbot about topics unrelated to my data (for example, “How do I make a cup of tea?”), it didn’t return any results from the Knowledge Base.

This proves that my chatbot is truly restricted to my uploaded documents. Instead of guessing or hallucinating answers, it only responds when relevant information exists in the Knowledge Base. This is exactly how Retrieval-Augmented Generation (RAG) should behave—grounding responses in my data and ignoring anything outside of it.

You can also turn off the Generate Responses setting to make the chatbot act as a pure search tool. In this mode, it won’t generate answers in natural language—instead, it will simply return the raw text snippets from the Knowledge Base that match your query.

This is useful if I want to verify exactly which documents or passages the chatbot is pulling from, without any extra interpretation or summarization by the AI model.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-bedrock_d5e8f1g2)

---

## Upgrading My Chatbot

I looked into increasing the number of source chunks, which are the individual pieces of text that my documents are broken into when embeddings are created. Each chunk is stored in the vector database and used for semantic search.

By increasing the number of chunks retrieved for each query, my chatbot can pull in more contextually relevant information before generating a response. This improves the accuracy and depth of the answers, since the model has a wider set of reference material to work with instead of relying on just one or two snippets.

I also added a custom prompt that tells my chatbot to answer questions as if it is my personal learning assistant. Whenever I ask about an AWS service, a project I’ve completed, or a skill I’ve gained, the chatbot should not only provide the direct answer but also recap the skills I learned while working on that project.

For example:

If I ask about S3, the chatbot should explain how I used it in my projects (like syncing documents to a Knowledge Base) and highlight the skills I gained (such as storage management, data organization, and Bedrock integration).

If I ask about IAM, it should remind me of the permissions and access control concepts I practiced, and how I applied them in securing my labs.

This ensures the chatbot doesn’t just return generic answers, but instead reinforces my AWS and AI project experience by weaving in the skills I developed.

After adjusting the number of source chunks and refining the generation prompt, my chatbot’s responses became much more accurate, detailed, and aligned with my projects.

Now, instead of pulling limited context or giving surface-level answers, the chatbot references multiple chunks of my documents and frames the response through the custom prompt I provided. This means it not only answers the question directly but also ties in the AWS services I used, the AI workflows I built, and the skills I developed in each project.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-bedrock_improved-response)

---

---
