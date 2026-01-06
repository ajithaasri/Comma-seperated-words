# Comma-seperated-words

items = input("Input comma seperated sequence of words: ")
words = [word for word in items.split(",")]
print(",".join(sorted(list(set(words)))))

OUTPUT:

Input comma seperated sequence of words: zebra, monkey, dinausor
 dinausor, monkey,zebra
