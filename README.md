# Word2Vec: Semantic Similarity & Word Analogy using Gensim

A hands-on Natural Language Processing (NLP) project exploring word embeddings, semantic similarity, and word analogy with Gensim and Google's pre-trained Word2Vec model.
Project Overview
Computers work with numbers, while human language is made up of words. Word embeddings represent words as numerical vectors so that algorithms can work with relationships between words.

In this project, the pre-trained word2vec-google-news-300 model is used to:
- Retrieve a numerical vector for a word.
- Inspect the vector dimensions.
- Find words with similar contexts.
- Calculate the similarity between two words.
- Explore word relationships through vector arithmetic.

# Project Objectives
1. Understand how Word2Vec represents words as vectors.
2. Load and use a pre-trained Word2Vec model with Gensim.
3. Explore semantic similarity between words.
4. Perform word analogy using vector arithmetic.
5. Understand practical applications of word embeddings in NLP.
Technologies and Libraries

# Technology	Purpose
Python	Programming language
Gensim	Access and work with Word2Vec embeddings
NumPy	Numerical vector operations (used by the model)
Jupyter Notebook	Interactive development environment
Google News Word2Vec	Pre-trained 300-dimensional word embeddings
Repository Structure
Word2Vec-Semantic-Similarity/
Word2Vec.ipynb       # Main project notebook
README.md            # Project documentation
requirements.txt     # Python dependencies

# Installation and Setup
1. Clone the repository
git clone https://github.com/aniruddhchougule22/Word2Vec-Semantic-Similarity.git
cd Word2Vec-Semantic-Similarity
Replace the repository URL above if you choose a different GitHub repository name.

2. (Optional) Create and activate a virtual environment
python -m venv .venv
On Windows PowerShell:
.venv\Scripts\Activate.ps1
On macOS or Linux:
source .venv/bin/activate
3. Install dependencies
pip install -r requirements.txt
4. Launch Jupyter Notebook
jupyter notebook
Open Word2Vec.ipynb and run the cells from top to bottom.
Implementation
1. Import libraries
import gensim.downloader as api
The downloader provides access to pre-trained Gensim models.
2. Load the pre-trained model
wv = api.load("word2vec-google-news-300")
This loads Google's pre-trained Word2Vec embeddings trained on Google News text. Each available word is represented by a vector with 300 dimensions. The first download is large (approximately 1.6 GB), so make sure you have sufficient disk space and a reliable internet connection.
3. Get a word vector
vec_king = wv["king"]
vec_king
This retrieves the 300-number vector associated with king.
4. Check the vector shape
vec_king.shape
Expected output:
(300,)
The shape indicates that the word is represented by 300 numerical values.
5. Retrieve another word vector
wv["cricket"]
This returns the vector representation of cricket.
6. Find similar words
wv.most_similar("cricket")
wv.most_similar("happy")
most_similar() returns words whose vectors are closest to the input word vector, along with similarity scores. The results depend on the model's learned contexts.
7. Calculate similarity between two words
wv.similarity("hockey", "sports")
This calculates cosine similarity between the vectors for hockey and sports. A higher score indicates that the two vectors point in a more similar direction. It measures similarity in the model's learned representation, not a guaranteed dictionary relationship.
8. Perform word analogy using vector arithmetic
vec = wv["king"] - wv["man"] + wv["woman"]
This demonstrates the commonly discussed relationship:
king - man + woman ≈ queen
The operation subtracts the man vector from king and adds the woman vector.
9. Find words closest to the resulting vector
wv.most_similar([vec])
This finds words whose vectors are closest to the calculated vector. queen is commonly expected near the top, although rankings and scores should be checked from the actual model output.

# Key Concepts
Concept	Explanation
Word Embedding	A numerical vector representation of a word.
Word2Vec	A method that learns word vectors from surrounding word contexts.
Pre-trained Model	A model trained beforehand on a large text corpus.
Semantic Similarity	Similarity between words based on their learned vector representations.
Cosine Similarity	A measure based on the angle between two vectors.
Word Analogy	Exploring relationships between words using vector arithmetic.
Applications of Word Embeddings
- Semantic search and information retrieval.
- Text classification and clustering.
- Recommendation systems.
- Chatbots and conversational systems.
- Document similarity.
- Other NLP tasks that use word representations.
Limitations and Notes
- The model may not contain every word. An unknown word can raise a KeyError when accessed directly.
- The Google News vectors are static: a word has one vector regardless of its sentence context. This differs from contextual embeddings used by models such as BERT.
- Similarity scores reflect patterns learned from the training data and can inherit its biases.
- The pre-trained model is very large; do not commit the downloaded model files to GitHub. Gensim can download and cache the model locally when api.load() is first called.

# Requirements
The project uses the following Python packages:
gensim
numpy
jupyter

# Author
Aniruddh Chougule
