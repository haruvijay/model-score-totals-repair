# Score utility
Python 3.10+; standard library only. Run from project root.
Run: python app.py
Existing checks: python checks.py
Regression: python regression_check.py (complete expected-value skeleton first)
TODO: Record actual problem, cause, fix, commands and one testing limit.

Problem: A small Python utility totals dummy student scores. First student is correct, but later totals wrongly include earlier scores. Reproduce failure, inspect the accumulator, establish a regression check, then fix and submit through a pull request.
 Python logic matches practiced score-accumulator debugging

Cause: Error was raised 
error- AssertionError: actual=[30, 40], expected=[30, 10] 

Fix: Replaced the total=0 inside the first outer loop. so, everytime in goes to other student total starts from zero.

commands:
find . -name '*.py' -not -path './.git/*'
grep -n 'total_scores' app.py scores.py
grep -n 'total' scores.py

testing limit: The program actually works for integer datatypes. For non-integers it is not tested.