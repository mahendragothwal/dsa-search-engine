# ⚡ DSA-Powered Search Engine

An ultra-fast, lightweight search engine built from scratch using Node.js. Instead of relying on external database search features, this engine implements core Data Structures and Algorithms (DSA) to parse, index, and retrieve text data with near-instant latency.

## 🧠 Algorithmic Architecture

This project was built to demonstrate how raw data structures can be utilized to handle heavy text-processing loads efficiently. 

### Core Data Structures Implemented
* **Inverted Index (Hash Maps / Dictionaries):** Maps content terms to their document occurrences, reducing text search time complexity from $O(N \times M)$ to $O(1)$ lookup time.
* **Trie (Prefix Tree):** Powers the real-time autocomplete and search suggestion feature, allowing for $O(L)$ prefix lookups (where $L$ is the length of the search word).
* **Min-Heap / Priority Queue:** Utilized for ranking search results based on relevance and frequency, ensuring the top $K$ results are returned in $O(N \log K)$ time.

### Search & Ranking Logic
* **Tokenization & Stop-Word Filtering:** Cleans raw input strings by stripping punctuation and filtering out common semantic stop-words (e.g., "the", "and", "is") before indexing.
* **TF-IDF (Term Frequency-Inverse Document Frequency):** Employs custom mathematical scoring to rank document relevance dynamically based on query rarity and density.

## 🛠️ Technical Stack
* **Backend:** Node.js, Express.js
* **Frontend:** Vanilla JavaScript, HTML5, CSS3 (EJS/Views)
* **Concepts:** Natural Language Processing (NLP) basics, String Matching, Graph/Tree Traversals.

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/mahendragothwal/dsa-search-engine.git](https://github.com/mahendragothwal/dsa-search-engine.git)
