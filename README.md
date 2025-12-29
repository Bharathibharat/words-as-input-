# words-as-input-
items = input("Input comma separated sequence of words: ")

words = [word.strip() for word in items.split(",")]

print(",".join(sorted(set(words))))
