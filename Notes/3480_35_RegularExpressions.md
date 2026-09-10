# Regular Expressions
__MATH 3480__ - Dr. Michael Olson

Reading:
* DataCamp: Regular Expressions in Python


REGular EXpression (regex): A set of rules that helps to match patterns in a string.
* Contains a combination of normal characters (a-z, A_Z, 0-9, !@#$%^&*()) and special metacharacters

`r"st\d\s\w{3,10}"`

* `r` in the front indicates it is a regex
* `st` looks for the patter (st) anywhere in the string
* `\` indicates a metacharacter
  * `\d` any digit (0-9)
  * `\s` any whitespace
  * `\w` any character for a word (a-z, A-Z, 0-9)
  * `{3,10}` repetitions

Why?
* Very powerful and fast
* Find and replace text
  * Can be used for very complex patterns
* Validate strings

```python
import re

re.findall(r"#movies", "Love #movies! I had fun yesterday going to the #movies!")
re.split(r"!", "Nice place to eat! I'll come back! Excellent meat!")
re.sub(r"yellow", "nice", "I have a yellow car and a yellow house in a yellow neighborhood.")
re.search(r"yellow", "I have a yellow car and a yellow house in a yellow neighborhood.")
```

```python
# \d metacharacter
winners = "The winners are: User9, UserN, User8"

re.findall(r"User\d", winners) # A valid digit
re.findall(r"User\D", winners) # An invalid digit

# \w metacharacter
re.findall(r"User\w", winners) # A valid letter or digit

sale = "This shirt is on sale, only $5 today!"
re.findall(r"\W\d", sale) # An invalid letter or digit

# \s metacharacter
statement = "I really like ice-cream"
re.findall(r"really\slike", statement)
re.sub(r"ice\Scream", "ice cream", statement)
```

A __quantifier__ indicates how many times a pattern is repeated. Indicated by `{}`.

Other metacharacters to help with quantifiers:
* `{3}` indicates it appears 3 times
* `+` indicates it appears once or more times
* `*` indicates it appears zero or more times
* `?` indicates it appears zero times or only once
* `{3,7}` indicates it appears between 3 and 7 times
* `{3,}` indicates it appears 3 or more times

Note: r"apple+" indicates that (e) is repeated one or more times, not that (apple) is repeated.

```python
# Repetitions

password = "password1234"

re.search(r"\w\w\w\w\w\w\w\w\d\d\d\d", password)
re.search(r"\w{8}\d{4}", password)
re.search(r"\w+\d*", "password1234")
re.search(r"\w+\d*", "password")

statement = "The color of this image is amazing. However, the colour blue could be brighter."
re.findall(r"colou?r", statement)

phone_numbers = "John: 1-966-847-3131 Michelle: 54-908-42-42424"
re.findall(r"\d{1,2}-\d{3}-\d{2,3}-\d{4,}", phone_numbers)
```

```python
re.search(r"(apple){2,}", "appleappleapple")
```

re.search() vs. re.match()
* re.search() looks for patterns anywhere in the string
* re.match() looks for patterns at the beginning of the string
   * re.match() is anchored to the beginning of the string

More metacharacters:
* `^` anchors the search to the start of the string
* `$` anchors the search to the end of the string
* `.` is a wildcard
* `\` is also an escape

```python
attendance = "4506 people attended the show"
# print(re.search(r"\d{4}", attendance))
# print(re.match(r"\d{4}", attendance))

# print(re.search(r"attend", attendance))
# print(re.match(r"attend", attendance))

my_string = "the 80s music was much better than the 90s"
re.findall(r"the\s\d+s", my_string)
re.findall(r"^the\s\d+s", my_string)
re.findall(r"the\s\d+s$", my_string)
re.findall(r"the\s.0s", my_string)

sale
re.findall(r"\$5", sale)
```

```python
# OR operator
my_string = "Elephants are the world's largest land animal! I would love to see an elephant one day."
re.findall(r"Elephant|elephant", my_string)

re.findall(r"[Ee]lephant", my_string)

lotr = "The oliphant in Lord of the Rings is similar to the elephant in real life"
re.findall(r"[eo]l[ei]phant", lotr)

my_string = "Yesterday I spent my afternoon with my friends: MaryJohn2 Clary3 JohnPhilip"
re.findall(r"[a-zA-Z]+\d+", my_string)
```

```python
phrase = "Students passing this class: Anthony, Ethan, Augustin"
re.search(r":.*Michael.*",phrase)
```

```python

```
