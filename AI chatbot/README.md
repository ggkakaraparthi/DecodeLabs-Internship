# PROJECT TITLE: AI Chatbot

# Description:

* CORE FUNCTIONALITY:
It simulates basic human interaction by responding to predefined user inputs using explicit if-else logic.

Instead of learning patterns like advanced AI, it follows hard-coded rules to decide how to reply.

---

# KEY FEATURES:

-> Handles greetings (like "hello", "hi") and exit commands.

-> Cleans and normalizes user input (converts "HELLO" to "hello").

-> Uses a dictionary (hash map) for efficient responses instead of long if-elif statements.

-> Provides a fallback response when it doesn't understand the input.

-> Runs continuously until the user types "exit".

---

# HOW TO RUN:

1) Install Python 3 on your computer.

2) Open the project folder in VS Code.

3) Open the terminal.

4) Run the chatbot using:

```
python chatbot.py
```

or

```
py chatbot.py
```

5) Type messages like:

```
hello
hi
how are you
help
thanks
bye
exit
```

6) Type **exit** to safely close the chatbot.

---

# SOURCE CODE:

## AI Chatbot

```python
# Dictionary to store chatbot responses

responses = {
    "hello": "Hi there! Welcome to DecodeLabs Chatbot.",
    "hi": "Hello! How can I help you today?",
    "how are you": "I'm doing great! Thanks for asking.",
    "thanks": "You're welcome!",
    "help": "I can respond to greetings, farewells, and simple questions.",
    "bye": "Goodbye! Have a great day."
}

# Infinite loop

while True:

    user_input = input("You: ").lower().strip()

    if user_input == "exit":
        print("Bot: Exiting... Goodbye!")
        break

    reply = responses.get(
        user_input,
        "Sorry! I could not understand that yet."
    )

    print("Bot:", reply)
```

---

# OUTPUT

```
You: hello
Bot: Hi there! Welcome to DecodeLabs Chatbot.

You: help
Bot: I can respond to greetings, farewells, and simple questions.

You: thanks
Bot: You're welcome!

You: exit
Bot: Exiting... Goodbye!
```

---

# AUTHOR

Name: Kakaraparthi Gandi Ganesh

Course: B.Tech - Information Technology

Organization: DecodeLabs

Project: Rule-Based AI Chatbot
