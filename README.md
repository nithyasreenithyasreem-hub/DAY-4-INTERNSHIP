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






26. You are given a list of numeric strings. Reverse the strings at odd indices of the list, and then add each reversed value to the string at the even index immediately before it. After adding, if the length of the resulting number is greater than 5, take the first 5 digits and store it in the corresponding index of a new output list.

Input: input_list = ["12345", "67890", "45678", "13579"]
Output: output_list = ["22221", "14320"]

input_list = ["12345", "67890", "45678", "13579"]

output_list = []

for i in range(0, len(input_list), 2):
    even = input_list[i]
    odd = input_list[i + 1][::-1]

    result = str(int(even) + int(odd))

    if len(result) > 5:
        result = result[:5]

    output_list.append(result)

print(output_list)

 

27. You are given a list of numeric strings. Multiply the strings at even indices by 2 and reverse the strings at odd indices. Then concatenate each pair (the even-indexed result followed by the odd-indexed result). If the resulting string is longer than 6 digits, keep only the last 6 digits in the output list.

Input: input_list = ["123", "456", "789", "321"]
Output: output_list = ["246654", "578123"]

input_list = ["123", "456", "789", "321"]
output_list = []
for i in range(0, len(input_list), 2):
    even = str(int(input_list[i]) * 2)
    odd = input_list[i + 1][::-1]
    result = even + odd
    if len(result) > 6:
        result = result[-6:]
    output_list.append(result)
print(output_list)

 

28. Given a list of strings, create a chain in which each subsequent string is derived from the previous string using these rules: if the previous string ends with a vowel, append its length to the current string; if it ends with a consonant, prepend the current string’s length to it; if it ends with a number, reverse the current string.

Input: arr = ["hello", "world", "code", "java"]
Output: result = ["hello", "world5", "edoc", "4java"]

arr = ["hello", "world", "code", "java"]
result = [arr[0]]
for i in range(1, len(arr)):
    previous = arr[i - 1]
    current = arr[i]
    if previous[-1].lower() in "aeiou":
        current = current + str(len(previous))
    elif previous[-1].isdigit():
        current = current[::-1]
    else:
        current = str(len(previous)) + current
    result.append(current)
print(result)

 

29. Given a list of daily temperatures, return a list such that, for each day in the input, it tells how many days you would have to wait until a warmer temperature. If there is no future day for which this is possible, put 0 instead.

Input: temperatures = [73, 74, 75, 71, 69, 72, 76, 73]
Output: result = [1, 1, 4, 2, 1, 1, 0, 0]

temperatures = [73, 74, 75, 71, 69, 72, 76, 73]
result = []
for i in range(len(temperatures)):
    count = 0
    for j in range(i + 1, len(temperatures)):
        if temperatures[j] > temperatures[i]:
            count = j - i
            break
    result.append(count)
print(result)

 
30. You are given a list of numeric strings. For strings at even indices (0, 2, 4, etc.), append the length of the string to itself. For strings at odd indices (1, 3, 5, etc.), prepend the length of the string to itself. If the resulting string exceeds 5 characters, take the first 5 characters and store it in a new output list.
Input: input_list = ["123", "4567", "890", "12345"]
Output: output_list = ["1233", "44567", "8903", "51234"]

input_list = ["123", "4567", "890", "12345"]
output_list = []
for i in range(len(input_list)):
    value = input_list[i]
    length = str(len(value))
    if i % 2 == 0:
        result = value + length
    else:
        result = length + value
    if len(result) > 5:
        result = result[:5]
    output_list.append(result)
print(output_list)


 
31. Given a string and a list of indices, replace the characters of the string at the given indices with a specified character.

Input: s = "hello"
indices = [1, 3]
replacement = "*"
Output: result = "h*l*o"

s = "hello"
indices = [1, 3]
replacement = "*"
result = list(s)
for i in indices:
    result[i] = replacement
result = "".join(result)
print(result)

 

32. Given two lists of strings, interleave them to form a single list. If one list is longer than the other, append the remaining elements of the longer list at the end.

Input: arr1 = ["a", "b", "c"]
arr2 = ["1", "2", "3", "4"]
Output: result = ["a", "1", "b", "2", "c", "3", "4"]

arr1 = ["a", "b", "c"]
arr2 = ["1", "2", "3", "4"]
result = []
n = max(len(arr1), len(arr2))
for i in range(n):
    if i < len(arr1):
        result.append(arr1[i])
    if i < len(arr2):
        result.append(arr2[i])
print(result)

 





