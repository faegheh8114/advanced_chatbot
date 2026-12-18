# Advanced Chatbot

A small bilingual chatbot built with Flask.

It is a rule-based chatbot with its own intent matching, plus an optional
semantic matching layer. It can recognise
different ways of asking the same question, handle small typing mistakes,
and keep a short conversation context for each user session.

I built it to understand how a chatbot works inside, so I wrote the matching
logic myself instead of using an existing chatbot service.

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

The chatbot takes the user's text, compares it with the intents defined in
advance, and picks the closest one. My first version used simple matching,
but that was not enough, because people ask for the same thing in different
ways.

For example:

```
"What is the price?"
"How much does it cost?"
```

Both questions should lead to the same intent. To handle this, I changed the
matching to combine substring matching, token overlap, and fuzzy similarity.

## Features

### Custom intent matching

The matching is written in Python. It combines three methods: exact
(substring) match, token overlap, and fuzzy matching with difflib. The main
reason for mixing them was typos, and the fact that people word the same
question in many different ways. The "How the matching works" section below
explains how the three fit together.

### Conversation context

Each browser session gets a random session ID, stored in Flask's signed
session cookie. On the server, the app keeps one chatbot instance per session
ID in memory (up to 500 sessions; the oldest is dropped after that). That
instance remembers the last intent, how many times in a row the bot did not
understand, and, for intents that ask a clarifying question, which question
is open. So a short reply like "yes" or "the first one" is read as an answer
to that question instead of a new message.

Each user has their own instance, so conversations do not affect each other.
Because the state lives in the memory of one process, it is lost on restart
and is not shared between workers. If the app needed that, I would move the
state to a store such as Redis.

### Bilingual support

The chatbot accepts English and Persian messages and answers in the same
language.

I used a simple Unicode check instead of a language detection library. The
chatbot looks at whether the input contains characters from the
Arabic-script Unicode range, which is enough to tell Persian from English in
this project. After it finds the intent, it picks the Persian or English
response. A full language detection model would have been more than the
project needed, since it only has to tell two languages apart.

### Web chat interface

The project has a simple chat page with message bubbles, avatars,
timestamps, and a typing indicator.

The hardest part here was getting the bubbles, timestamps, avatars and
typing indicator to line up with the JavaScript request and response flow. I
kept the interface fairly simple, because the focus of the project was the
chatbot and the intent matching, not frontend design. The frontend is kept
separate from the matching code.

## How the matching works

The three rule-based methods are not combined as a weighted average. They are
checked in order.

First, I look for a phrase-level substring match. If a known pattern appears
as a complete phrase in the user's message, I treat it as a high-confidence
match with a score of 1.0. If there is no substring match, I calculate both a
token-overlap score and a fuzzy-similarity score and use the higher of the
two. That score has to pass a confidence threshold of 0.78 before the intent
is accepted.

I did it this way because the three methods measure different things. A
substring match is strong evidence that the exact phrase is there, while
token overlap and fuzzy similarity are more useful for reordered words and
small spelling differences.

If two intents get similar scores, the result is decided by fixed
tie-breaking rules, not at random. The chatbot compares the scores first.
When they are equal, it uses the length of the matched pattern and then the
intent tag. So the same input always gives the same result.

I picked the 0.78 threshold by testing, not from a formula. I used it as a
confidence cutoff and then evaluated the classifier on a labelled test set. I
also added regression tests for cases where lower-confidence matching could
produce false positives.

A simple example is typing "helo" instead of "hello". Substring matching
does not find the pattern because one letter is missing, but fuzzy matching
still sees that the two are very similar and classifies it as a greeting.
Substring matching is better when the user includes the exact phrase inside
a longer message. For instance, "hi there, quick question for you" is
recognised directly because "hi" is an exact pattern.

### Optional semantic layer

There is also an optional semantic matcher in `semantic_matcher.py`. It uses
the multilingual sentence-transformers model
`paraphrase-multilingual-MiniLM-L12-v2` and compares the message with every
intent pattern by cosine similarity. It is off by default and only runs when
`SEMANTIC_MATCHING=1` is set and the packages in `requirements-semantic.txt`
are installed. If loading fails, the bot falls back to rule-based matching.

When it is on, it is only used if there is no exact phrase match. If both
matchers pick the same intent, the higher score is kept. If they disagree,
the semantic result wins only when its score is higher. The same 0.78
threshold applies.

It is not part of the default Render deployment, because sentence-transformers
pulls in PyTorch, which is too heavy for the free instance.

## Challenges and solutions

### False matches with short or common words

After I added fuzzy matching, very short inputs like "hi", "ok" or "no"
sometimes matched the wrong intent. Because of substring overlap and
character-level similarity, short words got unrealistically high scores
against patterns they had almost nothing to do with.

I fixed this by making the scoring stricter for short input, so fuzzy
similarity on its own is no longer enough to select an intent.

### Getting deployment right

The app ran fine locally, but getting it ready for production took some
work. I had to go through the Flask setup and the requirements. Most of it
was reading configuration carefully rather than fixing one single bug, and
after a few rounds of fixes it deployed and ran correctly.

Most of the debugging came from reading error messages and testing things
directly in the code, with the occasional search when a Flask or deployment
error needed more context.

### Managing user sessions

A chatbot has to keep each user's conversation separate. I added Flask
sessions to store short-term context and stop users from affecting each
other's conversations.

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

First, I would make the matching easier to follow, so it is clear why the
bot gives a particular answer.

After that, I would grow the intent data and measure the semantic layer on
the same test set, to see whether it actually helps with
paraphrases that rule-based matching misses, and turn it on in deployment if
it does.

I would also move the conversation state from the current in-memory store to
something like Redis if I wanted to run it with multiple workers or keep
conversations after a restart.

I would not replace the whole system with an LLM right away. I would start
by making the parts of the current design that cause problems more reliable
and able to handle more traffic.

## What I learned

The hardest part of this project was the intent matching itself. I started
out thinking simple text comparison would be enough, and quickly saw how
differently people phrase things compared to what is stored in the intents
file. I rewrote the matching several times, trying to balance two things
that pull in opposite directions: catching different wordings of the same
question without letting in wrong matches.

Managing session state was a smaller challenge of its own. Keeping each
user's conversation separate took more care than I expected.

If I started over, I would plan the project structure a bit more before
writing code:

- Add tests earlier instead of after the fact.
- Keep the matching logic separate from response generation from the start.
- Structure the intent data more carefully.

Still, doing it this way is how I learned how a chatbot works inside, and
why some approaches that sound reasonable fail in practice.

## Why I built this

I wanted to understand what happens behind a chatbot instead of only using
existing chatbot APIs. Building the intent matching myself showed me how
hard language processing is, especially how a small change in wording can
change the result completely.

It started as a simple rule-based chatbot, and over time I spent more of it
on matching strategies, testing, and making the results reliable.

## Limitations

This chatbot follows rules. It does not generate new answers the way large
language models do. It picks responses from predefined intents, based on the
matching logic described above.

For this version I chose not to use an LLM or an external API, because the
point was to understand and build the intent matching myself. The semantic
layer is meant for more complex paraphrases, but it is optional, and the
evaluation numbers above are for the rule-based matching only. The rule-based
layer stays in place for matches that are easy to predict and test.

## License

This project is open source and available for learning and portfolio
purposes.
