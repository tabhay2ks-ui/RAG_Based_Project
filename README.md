# How to use this RAG AI Teaching assistant on your own data
## Step 1 - Collect your videos
Move all the video file to the videos folder

## Step 2 - Convert to mp3
convert all the video file to mp3 by running video_to_mp3

## Step 3 - Convert mp3 to json
convert all the mp3 file to json by running mp3_to_json

## Step 4 - Convert the json files to vectors
Use the preprocess_json to convert the json files to a dataframe with embeddings and save it as a joblib pickle

For better result, Reduce the number of chunkng by mergeing the chunks using merge_chunks.

## Step 5 - Prompt generation and feeding to LLM
Read the joblib file and load it into the memory. Then create a relevent prompt as per the user quary and feed it to the LLM

# Conclusion
This project successfully demonstrates the integration of Local LLMs (Ollama/Llama 3.2) with RAG (Retrieval-Augmented Generation) to create a specialized search engine for educational video content. By indexing the first 18 videos of the Sigma Web Development course, the system eliminates the need for manual scrubbing through timelines. This architecture proves that high-performance, private, and cost-effective AI assistants can be built using open-source tools to enhance the learning experience of comprehensive bootcamps like The Ultimate Job Ready Data Science course.

# 🚀 Future Improvements & Scalability
To transition this project from a local prototype to a production-grade educational tool, the following enhancements are planned:
1. Advanced Model Integration (GPT-5)
    While Llama 3.2 provides excellent local performance, integrating next-generation frontier models like OpenAI’s GPT-5 will significantly enhance the system's reasoning capabilities. This will allow for:
    Deeper conceptual explanations of complex Web Development topics.
    Better handling of nuanced queries that span multiple video lessons.
2. Persistent Vector Database Scaling
    To move beyond the initial 18 videos, the project will implement a dedicated Vector Database (such as ChromaDB, Pinecone, or Milvus). This will enable:
    Efficient indexing of hundreds of hours of video content.
    Metadata filtering to allow users to search by specific course modules or difficulty levels.
    Persistent storage, ensuring the system doesn't need to re-index files on every session.
3. Real-Time Response Streaming
    To optimize the user experience and reduce perceived latency, Server-Sent Events (SSE) or OpenAI’s Streaming API will be implemented. This allows:
    Near-instant feedback as the model generates text word-by-word.
    A more fluid, conversational feel that mimics modern AI interfaces.
4. Interactive Web Interface
    Transitioning from a terminal-based or backend-only system to a full-stack application by:
    Dedicated UI: Developing a React or Next.js dashboard where users can query the Sigma Web Development syllabus visually.
    Website Integration: Embedding the RAG-based search tool directly into an existing learning management system (LMS) or portfolio site for easier access.