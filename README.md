# Advanced Chatbot

A small chatbot in Flask that talks in English and Persian.

There's no AI service behind it. I wrote the matching myself: you type something, it guesses which "intent" you mean (greeting, price, opening hours, a joke...) and answers. It copes with typos, with the same question asked in different words, and it remembers a little bit of the conversation.

I wanted to see what actually happens inside a chatbot. Calling an API would have hidden exactly the part I was curious about.

## Live demo

Try it here: https://advanced-chatbot-16cy.onrender.com

The first request can take around 30 seconds, because the free Render
instance has to wake up after being idle.

## Screenshots

### Chat interface

![Chat interface](screenshots/screen1.png)

### Example conversation

![Example conversation](screenshots/screen2.png)

### Intent matching example

![Intent matching example](screenshots/screen3.png)

## Project overview

Version one just compared strings. It broke almost right away, because people never ask the same way twice:

```
"What is the price?"
"How much does it cost?"
```

Same question, zero words in common except "the". So I ended up mixing three checks: substring, token overlap and fuzzy similarity.

## Features

### Intent matching

All in Python, with `difflib` for the fuzzy part. Typos were the big reason for fuzzy matching. Someone types "helo" or "byee" and still expects an answer. The section below explains in which order the three checks run.

### Conversation context

Each browser gets a random ID in Flask's signed cookie. On the server I keep one chatbot object per ID in memory, up to 500 of them; after that the oldest goes. The object remembers the last intent, how many times in a row it didn't understand you, and whether it just asked you something.

That last part matters for pricing. Ask about prices and the bot asks something back, like whether you want to be connected to sales. Then a short "yes" or "sure" is read as the answer to that, not as a brand new message.

Downside: it all lives in one process. Restart the app and it's gone, and two workers wouldn't share it. Redis would fix that if I ever need it.

### English and Persian

Write in Persian, get a Persian answer. Write in English, get English.

Detection is one check: does the text contain any letters from the Arabic-script range of Unicode? If yes, it's Persian. For two languages that's enough, and I didn't want a whole language detection library for one if-statement. Some Persian patterns are in `intents.json` too, like "ممنون", "چطوری" and "یه جوک بگو".

### Chat page

Bubbles, avatars, timestamps and a typing indicator. Getting those to appear in the right order with the JavaScript fetch calls took longer than I expected. I kept the page simple on purpose. The interesting part was the matching, not the CSS, and the front end doesn't know anything about how matching works.

## How the matching works

It's not a weighted average. The checks run one after another:

1. Is a known pattern inside the message as a whole phrase? Then score 1.0, done. "hi there, quick question for you" hits "hi" this way.
2. If not, compute token overlap and fuzzy similarity, keep whichever is higher.
3. Below 0.78, the bot says it didn't get it.

Why three? They catch different things. Substring is the strongest evidence. Token overlap handles words in a different order. Fuzzy handles "helo" for "hello", where substring finds nothing because a letter is missing.

Ties: if two intents score the same, the longer matched pattern wins, then the intent name decides. No randomness, so the same input always gives the same answer. Tests depend on that.

The 0.78 didn't come from a formula. I tried values against the labelled test set and kept the lowest one that didn't start matching the out-of-scope questions. I also wrote regression tests for the cases where a lower threshold produced wrong matches.

### Optional semantic layer

Later I added `semantic_matcher.py`. It uses the multilingual model `paraphrase-multilingual-MiniLM-L12-v2` and cosine similarity against every pattern. It's off unless you set `SEMANTIC_MATCHING=1` and install `requirements-semantic.txt`, and if the model fails to load, the bot just carries on without it.

It only kicks in when there's no exact phrase match. Same intent as the rules? Keep the higher score. Different intent? It wins only with a higher score. 0.78 still applies. It's not on Render, since sentence-transformers drags in PyTorch and the free plan can't handle that.

## Challenges and solutions

### Short words matching the wrong thing

Right after I added fuzzy matching, "hi", "ok" and "no" started landing on random intents. Two-letter words share a letter or two with lots of patterns, and difflib happily gives that a high ratio. "you" against "yo" scores 0.8, for example.

The fix: stricter scoring for short input, and no fuzzy matching at all for patterns shorter than three characters. Now "yes" and "no" on their own match nothing, while "hi" still matches exactly and "byee" still ends up as goodbye. There are tests for each of those.

### Deployment

Locally it was fine. Render was another story: the Flask setup, the requirements file, the start command in the `Procfile`. No single big bug, just a lot of reading configs and error messages until it ran.

### Sessions

At first I worried about one user's context leaking into someone else's chat. That's why each session gets its own chatbot object.

## Evaluation

The chatbot was evaluated with `evaluate.py` on a labelled test set of 79
queries (`data/intent_test.json`), 13 of which are out of scope and should
not match any intent. These results are for the default rule-based matching,
without the semantic layer:

| Metric | Score |
|--------|-------|
| Accuracy | 92.4% |
| Macro Precision | 97.4% |
| Macro Recall | 92.3% |
| Macro F1 | 94.2% |

## Tech stack

| Area | Technology |
|------|------------|
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Matching Logic | difflib and custom scoring |
| Data | JSON-based intents |
| Testing | pytest |
| Deployment | Render |

## Project structure

```text
advanced_chatbot/
│
├── app.py                    Flask app and per-session chatbot instances
├── chatbot.py                Normalization, rule-based matching, conversation state
├── semantic_matcher.py       Optional sentence-embedding matcher
├── evaluate.py               Accuracy, precision, recall, F1 and confusion matrix
├── intents.json              Intents, patterns and responses (English and Persian)
├── Procfile                  gunicorn start command for Render
├── requirements.txt          Packages needed to run the app
├── requirements-dev.txt      Adds pytest
├── requirements-semantic.txt Adds sentence-transformers
│
├── data/
│   └── intent_test.json      Labelled test queries for evaluate.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   └── script.js
│
└── tests/
    ├── conftest.py
    ├── test_app.py
    ├── test_classification.py
    ├── test_conversation.py
    ├── test_intents_config.py
    └── test_normalization.py
```

## Installation

Clone the repository:

```bash
git clone https://github.com/faegheh8114/advanced_chatbot.git
cd advanced_chatbot
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it.

On Windows:

```bash
venv\Scripts\activate
```

On macOS or Linux:

```bash
source venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the app:

```bash
python app.py
```

Then open:

```text
http://127.0.0.1:5000
```

To try the optional semantic layer:

```bash
pip install -r requirements-semantic.txt
SEMANTIC_MATCHING=1 python app.py
```

## Running tests

Install the test dependency and run the suite:

```bash
pip install -r requirements-dev.txt
pytest
```

To run the evaluation:

```bash
python evaluate.py
```

## Future improvements

- Make it easier to see why the bot picked an answer.
- More intent data, and an honest test of the semantic layer on the same test set. If it helps, turn it on in deployment.
- Move conversation state to Redis, so it survives restarts and works with several workers.

I wouldn't jump to an LLM. I'd rather fix the weak parts of what's here first.

## What I learned

The matching was the hard part. I thought plain text comparison would be enough, and it wasn't even close. I rewrote that logic several times. Loosen it and wrong answers creep in; tighten it and normal questions stop matching. Finding the middle took most of the project.

Sessions were smaller but still took more care than I planned for.

If I started again I would:

- write tests from day one, not at the end
- keep matching and response generation apart from the beginning
- think about the intent file structure before filling it

Doing it the slow way is what taught me how this stuff works, and why some ideas that sound fine on paper fall apart with real input.

## Limitations

It follows rules. It can't come up with an answer that isn't in `intents.json`. I left out LLMs and external APIs on purpose for this version, since building the matching myself was the whole point. The evaluation numbers above are for the rule-based matching only, not the semantic layer.

## License

Open source, free to use for learning and portfolio purposes.
