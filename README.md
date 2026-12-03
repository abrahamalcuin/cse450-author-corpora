# CSE 450 author corpora

Three UTF-8 plain-text corpora prepared for an LSTM/RNN authorship experiment:

- `jane_austen_cleaned.txt` — the prepared Jane Austen corpus from the BYU-I CSE 450 course
- `elizabeth_gaskell_cleaned.txt` — six novels by Elizabeth Gaskell
- `george_eliot_cleaned.txt` — six novels by George Eliot

The Project Gutenberg headers, footers, license blocks, and front matter were removed. The Gaskell and Eliot files retain Gutenberg-style hard line wrapping and blank-line paragraph boundaries to stay close to the Jane Austen corpus used by the CSE 450 starter notebook. The Austen file is an unchanged copy of the course corpus.

The underlying books are public-domain works sourced from Project Gutenberg. Users outside the United States should check the copyright rules that apply where they live.

## Finished Colab notebook

[Open the complete three-author LSTM notebook in Google Colab](https://colab.research.google.com/github/abrahamalcuin/cse450-author-corpora/blob/main/cse450_lstm_three_authors_finished.ipynb). Select a GPU runtime, choose **Run all**, and approve the Google Drive prompt.
