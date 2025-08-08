## 🔗 ladderLength Function
📌 Description
The ladderLength function computes the length of the shortest transformation sequence from a beginWord to an endWord, such that:

Only one letter can be changed at a time.

Each transformed word must exist in the given wordList.

The transformation must end at endWord.

If no such sequence exists, the function returns 0.

This is an implementation of the Word Ladder problem using Breadth-First Search (BFS).

## 🧠 How It Works
Converts wordList to a set for O(1) lookups.

Uses a queue (deque) to track the current word and transformation steps.

For each word, it:

Tries all possible one-letter changes.

If the changed word is in the set, it’s added to the queue.

If it matches the endWord, the function returns the step count.

## 🔧 Function Definition
python
Copy
Edit
from collections import deque

def ladderLength(beginWord, endWord, wordList):
    word_set = set(wordList)
    if endWord not in word_set:
        return 0

    queue = deque([(beginWord, 1)])

    while queue:
        word, steps = queue.popleft()
        for i in range(len(word)):
            for c in 'abcdefghijklmnopqrstuvwxyz':
                next_word = word[:i] + c + word[i+1:]
                if next_word == endWord:
                    return steps + 1
                if next_word in word_set:
                    word_set.remove(next_word)
                    queue.append((next_word, steps + 1))
    return 0
## 🧪 Example Usage
python
Copy
Edit
beginWord = "hit"
endWord = "cog"
wordList = ["hot", "dot", "dog", "lot", "log", "cog"]

print(ladderLength(beginWord, endWord, wordList))  # Output: 5
Explanation:

hit → hot → dot → dog → cog — 5 steps.

## 🕒 Time & Space Complexity
Time Complexity: O(N × M²),
where N = number of words in wordList, and M = length of each word.

Space Complexity: O(N) — for the word set and the BFS queue.

## ✅ Requirements
Python 3.x

No external libraries (except collections, which is built-in)

