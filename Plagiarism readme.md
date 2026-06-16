# AI-Based Plagiarism Detection System

## Project Description

The AI-Based Plagiarism Detection System is a machine learning project developed using Python that identifies similarities between text documents. The system analyzes multiple text files, converts the text into numerical representations using TF-IDF (Term Frequency–Inverse Document Frequency), and measures document similarity through Cosine Similarity.

This project can be used as a basic plagiarism checker for comparing student assignments, reports, articles, or other textual content.

---

## Objectives

- Detect duplicate or highly similar content among documents.
- Apply Natural Language Processing (NLP) techniques for text comparison.
- Generate similarity scores to help identify possible plagiarism.
- Demonstrate the practical use of machine learning in text analysis.

---

## Key Features

- Compares multiple text documents automatically.
- Uses TF-IDF Vectorization for text feature extraction.
- Calculates document similarity using Cosine Similarity.
- Generates a plagiarism report with similarity percentages.
- Simple and beginner-friendly implementation.
- Easily expandable for larger datasets.

---

## Technologies and Libraries

- Python
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity
- OS Module

---

## Project Workflow

1. Read all text documents from the specified folder.
2. Store document contents in memory.
3. Convert textual data into TF-IDF vectors.
4. Compare document vectors using Cosine Similarity.
5. Calculate similarity scores between document pairs.
6. Display a plagiarism report with percentage matches.

---

## Project Structure
Plagiarism-Detection-System/
│
├── text1.txt
├── text2.txt
├── text3.txt
├── Plagiarism.ipynb
├── requirements.txt


---

## Algorithm Used

### TF-IDF Vectorization

TF-IDF transforms text into numerical vectors by measuring the importance of words in a document relative to all documents.

### Cosine Similarity

Cosine Similarity measures the angle between two document vectors and returns a value between 0 and 1:

- 0 → Completely different documents
- 1 → Identical documents

Higher similarity values indicate a greater possibility of plagiarism.

---

## Sample Output
PLAGIARISM REPORT
--------------------------------------------------
File 1: text1.txt
File 2: text3.txt
Similarity: 100.00%
--------------------------------------------------
File 1: text1.txt
File 2: text2.txt
Similarity: 17.97%
--------------------------------------------------
File 1: text2.txt
File 2: text3.txt
Similarity: 17.97%



---

## Installation Guide

### Clone the Repository

```bash
git clone <repository-url>
cd Plagiarism-Detection-System

Install Required Packages
pip install scikit-learn

or

pip install -r requirements.txt
Running the Project

Launch Jupyter Notebook:

jupyter notebook

Open:

Plagiarism.ipynb

Run all cells to generate the plagiarism analysis report.

Author

Prudhvi D

Internship Project

Task: Combat Online Plagiarism Using Artificial Intelligence

This project was developed as part of an internship to demonstrate how AI and Machine Learning techniques can be used to identify similarities in textual documents and assist in plagiarism detection.


This version is more detailed, professional, ATS/GitHub friendly, and sufficiently different from your friend's README while still 
