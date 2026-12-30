# Code Alpha Internship Projects

This repository contains two notebook projects completed during the Code Alpha internship.

## Projects

### Markov Chain Music Generation

A symbolic music experiment that reads MIDI files, extracts note and chord events, builds a first-order Markov transition model and writes a generated sequence to a new MIDI file.

Notebook: [markov_music_generation.ipynb](markov_music_generation.ipynb)

The MIDI files used by the notebook are stored in `datas/midi dataset`.

### Computer Science FAQ Chatbot

A retrieval-based chatbot that matches a user's question against a CSV collection of Computer Science questions. It uses TF-IDF vectorization and cosine similarity to select the closest stored answer.

Notebook: [computer_science_faq_chatbot.ipynb](computer_science_faq_chatbot.ipynb)

The question and answer data is stored in `mofe.csv`.

## Setup

Use Python 3.11 or a compatible supported version.

```bash
python -m venv .venv
```

Activate the environment, then install the packages:

```bash
pip install -r requirements.txt
```

Open the notebooks with Jupyter or upload them to Google Colab. Run the cells in order.

## Notes

The music notebook uses a first-order Markov model, not an LSTM. The FAQ chatbot retrieves stored answers and does not generate new answers. Both projects are learning experiments and have clear limitations in sequence structure and question coverage.

## Repository

[View source code](https://github.com/Tommy278710/code-alpha-intern-tasks)
