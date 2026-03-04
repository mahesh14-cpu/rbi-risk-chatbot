🏦 RBI Risk Guidelines Chatbot

 Project Description
Chatbot built using LangChain and RAG to answer questions about RBI Financial and Operational Risk Guidelines.

Technologies Used
- LangChain
- Hugging Face
- FAISS Vector Database
- sentence-transformers
- Jupyter Notebook

Setup Instructions

### 1. Install Libraries
```
pip install langchain langchain-community langchain-huggingface
pip install sentence-transformers faiss-cpu pypdf huggingface_hub
pip install langchain-text-splitters langchain-core
```

### 2. Add your Hugging Face Token
```python
HF_TOKEN = "your_token_here"
```

### 3. Add PDF Files
- financial_risk.pdf
- operations_risk.pdf

### 4. Run Notebook
Run all cells in order.

## Sample Questions
- What is credit risk?
- Explain operational risk types
- What is liquidity risk management?
- What is interest rate risk?
- Explain RAROC framework
"""

with open("README.md", "w") as f:
    f.write(readme)

print("✅ README.md बनला!")
```

---

## STEP 4: GitHub वर Upload करा

### 4.1 GitHub वर New Repository बनवा:
1. **github.com** उघडा
2. **"New Repository"** click करा
3. Name द्या: `rbi-risk-chatbot`
4. **Public** select करा
5. **"Create Repository"** click करा

### 4.2 Files Upload करा:
1. Repository मध्ये **"uploading an existing file"** click करा
2. या files drag & drop करा:
   - ✅ `RBI_Chatbot.ipynb`
   - ✅ `README.md`
   - ✅ `.gitignore`
   - ✅ `financial_risk.pdf`
   - ✅ `operations_risk.pdf`
  

3. **"Commit changes"** click करा

---

 ✅ Done!

