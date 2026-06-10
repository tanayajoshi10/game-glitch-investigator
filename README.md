# 🎮 Game Glitch Investigator: The Impossible Guesser

## 🚨 The Situation

You asked an AI to build a simple "Number Guessing Game" using Streamlit.
It wrote the code, ran away, and now the game is unplayable. 

- You can't win.
- The hints lie to you.
- The secret number seems to have commitment issues.

## 🛠️ Setup

1. Install dependencies: `pip install -r requirements.txt`
2. Run the broken app: `python -m streamlit run app.py`

## 🕵️‍♂️ Your Mission

1. **Play the game.** Open the "Developer Debug Info" tab in the app to see the secret number. Try to win.
2. **Find the State Bug.** Why does the secret number change every time you click "Submit"? Ask ChatGPT: *"How do I keep a variable from resetting in Streamlit when I click a button?"*
3. **Fix the Logic.** The hints ("Higher/Lower") are wrong. Fix them.
4. **Refactor & Test.** - Move the logic into `logic_utils.py`.
   - Run `pytest` in your terminal.
   - Keep fixing until all tests pass!

## 📝 Document Your Experience

- [ ] Describe the game's purpose -> my experience in this game is that we are given a number and we're supposed to guess it. it ideally should say that if we are too low or too high.
- [ ] Detail which bugs you found -> i found two bugs in the logic where in logic_utils.py, it wasn't outputting if we are too high or too low so the guesser can't know where they are going. I also found another bug in app.py where the if statement with % 2 was converting our stuff to a string on even attempts as well as the hints saying its too high or too low on the wrong side
- [ ] Explain what fixes you applied -> i just added a simple line to that if statement, switched the outputted comments and added in the messages to make sure the player can actually get them.

## 📸 Demo Walkthrough

Describe your fixed game in numbered steps so a reader can follow along without watching a video:

1. first, go on the website and DO NOT CLICK developer debug info, this will give away the answer. 
2. put in any number and see if you are too high or too low, feel free to use a hint which will tell you if you're too high or too low
3. you have 7 attempts so use them wisely!

**Screenshot** *(optional)*: <!-- Insert a screenshot of your fixed, winning game here -->

## 🧪 Test Results

```
# Paste your pytest output here, e.g.:
tests/test_game_logic.py ...                                                                                          [100%]

===================================================== 3 passed in 0.01s =====================================================
# pytest tests/
# ========================= X passed in 0.XXs =========================
```

## 🚀 Stretch Features

- [ ] [If you choose to complete Challenge 4, describe the Enhanced UI changes here — a screenshot is optional]
