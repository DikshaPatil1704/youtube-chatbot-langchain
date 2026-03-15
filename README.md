# YouTube RAG Chatbot using LangChain

## Project Overview

This project builds an AI chatbot that can answer questions from a YouTube video.
The chatbot extracts the video transcript and uses Retrieval Augmented Generation (RAG) to generate accurate answers.

The system retrieves relevant transcript sections and uses a language model to generate responses.

## Features

* Extracts YouTube video transcripts automatically
* Splits transcript text into smaller chunks
* Generates embeddings using HuggingFace models
* Stores embeddings in a FAISS vector database
* Retrieves relevant content using semantic search
* Generates answers using a language model
* Implements a Retrieval Augmented Generation (RAG) pipeline

## Technologies Used

* Python
* LangChain
* HuggingFace Transformers
* FAISS Vector Database
* YouTube Transcript API

## Project Workflow

1. Extract transcript from YouTube video
2. Convert transcript into text
3. Split text into chunks using LangChain TextSplitter
4. Generate embeddings using HuggingFace
5. Store embeddings in FAISS vector database
6. Retrieve relevant chunks for a user query
7. Use an LLM to generate the final answer

## Example Questions

Users can ask questions such as:

* What is the main topic of the video?
* Summarize the video
* Explain the concept discussed in the video
* What are the key points mentioned?

##Future Improvements

* Support multiple YouTube videos
* Add conversational memory
* Build a Streamlit web interface
* Improve retrieval accuracy

## Author

Diksha Patil
