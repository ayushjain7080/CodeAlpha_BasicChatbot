# CodeBot: Basic Chatbot

A simple rule-based chatbot written in Python, built as **CodeAlpha Task 4**.

CodeBot replies to a set of predefined phrases. It does not use AI or machine learning.

## Features

- Responds to greetings, thanks, good morning and good night
- Tells you its name and what it can do
- Ignores letter case and extra spaces at the start or end
- Handles empty input and unrecognised messages
- Exits on a goodbye phrase

## Supported Inputs

| Category | Phrases |
|----------|---------|
| Greetings | `hello`, `hi`, `hey`, `hii`, `hello there` |
| Wellbeing | `how are you`, `how are you doing`, `how its going` |
| Name | `what is your name`, `what's your name`, `your name`, `who are you` |
| Help | `help`, `what can you do` |
| Thanks | `thank you`, `thanks`, `thank u` |
| Time of day | `good morning`, `good night` |
| Exit | `bye`, `goodbye`, `exit`, `quit`, `see you` |

Phrases must match exactly, so adding punctuation (for example, `how are you?`) gives the default reply.

## Requirements

- Python 3
- No external libraries

## How to Run

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Run:

```bash
python chatbot.py
```

On some systems, use `python3 chatbot.py`.

## Sample Conversation

```text
=== CODEBOT ===
A simple rule-based chatbot
Type 'bye' anytime to exit

You: hello
Bot Hey! Nice to meet you 😊
You: thanks
Bot You're welcome Happy to help.
You: bye
Bot: Goodbye Have a nice day 👋
```

## Concepts Used

- Functions
- `if` conditions
- Lists and strings
- `while` loop
- Input and output

## Future Improvements

- Ignore punctuation in user input
- Store responses in a dictionary
- Add more topics and varied replies
