This notebook implements a retrieval-based Question Answering system that extracts relevant information from policy documents using TF-IDF vectorization and cosine similarity.
Problem Statement
The objective of this assignment is to design a lightweight Question Answering system that retrieves relevant information from multiple organizational policy documents such as Leave Policy, IT Policy, and Travel Policy.

The system must:

Retrieve relevant information before answering
Display the source document used
Return a fallback message if no relevant information is found
Use only free tools and lightweight retrieval techniques
Methodology
This system follows a classical Information Retrieval pipeline:

Load policy documents into memory.
Split documents into sentence-level retrieval units.
Convert sentences into TF-IDF vector representations.
Transform user query into TF-IDF vector.
Compute cosine similarity between query and all sentences.
Retrieve highest scoring sentence above similarity threshold.
Display answer along with the source document name.
