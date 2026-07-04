# intiate python virtual environment

python -m vevn venv

source venv/bin/activate

#  load define packages

pip install streamlit langchain langchain-community sentence-transformers chromadb pypdf python-dotenv langchain-google-genai

## run the app.py 
python -m streamlit run app.py