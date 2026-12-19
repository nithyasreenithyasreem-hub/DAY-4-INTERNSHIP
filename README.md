# DAY-4-INTERNSHIP

# Remove all vowels from Mysore
Code:
s = "Mysore"
result = ""
for i in s:    
    if i not in "aeiouAEIOU":        
        result += i
print(result)

Output:
Mysr


#Find ASCII sum and check divisibility by 4 and 5
Code:
s = "abc"
total = 0
for i in s:
    total += ord(i)
    print("Sum:", total)
    if total % 4 == 0 and total % 5 == 0:    
        print("Yes")
    else:    
        print("NA")


Output:
Sum: 294
NA


# Reverse Bangalore without built-in functions
Code:
s = "Bangalore"
rev = ""
for i in s:    
    rev = i + rev
print(rev)


Output:
erolagnaB


# Check whether Java is a palindrome (ignore case)
Code:
s = "Java"
rev = ""
for i in s:    
    rev = i + rev
    if s.lower() == rev.lower():    
        print("Palindrome")
    else:    
        print("Not Palindrome")


Output:
Not Palindrome


#Count vowels and consonants in Technology
Code:
s = "Technology"
v = 0
c = 0
for i in s:    
    if i.lower() in "aeiou":        
        v += 1    
    else:        
        c += 1
        print("Vowels:", v)
        print("Consonants:", c)


Output:
Vowels: 3
Consonants: 7


# Find the first non-repeating character in developer
Code:
s = "developer"
for i in s:    
    if s.count(i) == 1:        
        print(i)       
        break


Output:
d


# Replace every a with @ in Karnataka
Code:
s = "Karnataka"
result = ""
for i in s:   
    if i == "a":        
        result += "@"    
    else:        
        result += iprint(result)


Output:
K@rn@t@k@


# Convert learning to uppercase and reverse it
Code:
s = "learning"
s = s.upper()
rev = ""
for i in s:   
    rev = i + rev
    print(rev)


Output:
GNINRAEL


# Check whether two strings are anagrams
Example: listen and silent.

Code:
s1 = "listen"
s2 = "silent"
if sorted(s1) == sorted(s2):    
    print("Anagram")
else:    
    print("Not Anagram")


Output:
Anagram


# Extract digits from abc123xyz456 and find their sum
Code:
s = "abc123xyz456"
total = 0
for i in s:    
    if i.isdigit():        
        total += int(i)print(total)


Output:
21


# Find the most frequent character in management
If there is a tie, return the smallest character alphabetically.

Code:
s = "management"
max_count = 0
result = ""
for i in sorted(s):    
    if s.count(i) > max_count:       
        max_count = s.count(i)        
        result = iprint(result)


Output:
a


# Remove duplicate characters from Mississippi
Code:
s = "Mississippi"
result = ""
for i in s:    
    if i not in result:        
        result += i
        print(result)


Output:
Misp


# Check whether Programming contains only unique characters
Code:
s = "Programming"
if len(s) == len(set(s)):    
    print("Unique")
    else:    print("Not Unique")


Output:
Not Unique


# Extract numbers and find their sum from hello123world456
Code:
s = "hello123world456"
num = ""
total = 0
for i in s:    
    if i.isdigit():        
        num += i    
    else:        
        if num != "":           
            total += int(num) 
        num = ""
        if num != "":    
            total += int(num)
print(total)


Output:
579



# Reverse the words in Hello World from Java
Code:
s = "Hello World from Java"
words = s.split()
rev = []
for i in words:    
    rev.insert(0, i)
    print(" ".join(rev))


Output:
Java from World Hello


16. Find the longest substring without repeating characters
String: abcabcbb

Code:
s = "abcabcbb"
result = ""
for i in range(len(s)):    
    temp = ""    
    for j in range(i, len(s)):        
        if s[j] not in temp:            
            temp += s[j]        
        else:            
            break    
        if len(temp) > len(result):        
            result = temp
    print(result)
print(len(result))


Output:
abc
3


# Check whether abcd1234 is alphanumeric
Code:
s = "abcd1234"
if s.isalnum():    
    print("Alphanumeric")
else:   
    print("Not Alphanumeric")


Output:
Alphanumeric

# Replace spaces with underscores
Code:
s = "open ai chat"
result = ""
for i in s:    
    if i == " ":        
        result += "_"    
    else:        
        result += iprint(result)


Output:
open_ai_chat


# Count the occurrence of each character in statistics
Code:
s = "statistics"
for i in s:    
    if s.index(i) == s.find(i):        
        print(i, ":", s.count(i))


Output:
s : 3
t : 3
a : 1
i : 2
c : 1


# Toggle the case of each character in AbCdeF
Code:
s = "AbCdeF"
result = ""
for i in s:    
    if i.isupper():        
        result += i.lower()    
    else:        
        result += i.upper()
        print(result)


Output:
aBcDEf


# Find the smallest and largest substring of length 3
String: welcometojava

Code:
s = "welcometojava"
small = s[0:3]
large = s[0:3]
for i in range(len(s) - 2):    
    sub = s[i:i+3]    
    if sub < small:        
        small = sub    
        if sub > large:        
            large = subprint("Smallest:", small)
    print("Largest:", large)


Output:
Smallest: ava
Largest: wel


# Check if Abcdef starts with a vowel and ends with a consonant
Code:
s = "Abcdef"
if s[0].lower() in "aeiou" and s[-1].lower() not in "aeiou":    
    print("Yes")
else:    
    print("No")


Output:
Yes


# Separate letters and numbers from level12345
Code:
s = "level12345"
letters = ""
numbers = ""
for i in s:    
    if i.isalpha():        
        letters += i    
    elif i.isdigit():        
        numbers += i
        print("Letters:", letters)
        print("Numbers:", numbers)


Output:
Letters: level
Numbers: 12345


# Find all substrings of abc
Code:
s = "abc"
for i in range(len(s)):    
    for j in range(i+1, len(s)+1):        
        print(s[i:j])


Output:
a
ab
abc
b
bc
c


# Shift all characters by 2 positions in ASCII
Example: H becomes J.

Code:
s = "HelloWorld"
result = ""
for i in s:    
    result += chr(ord(i) + 2)
    print(result)


Output:
JgnnqYqtnf
