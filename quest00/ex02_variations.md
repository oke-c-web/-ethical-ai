# 1
# Modify your palindrome function to:

* Ignore spaces and punctuation.

* Be case-insensitive.

* Return the position where the string stops being a palindrome (if not one).

# 2
# After your first attempt, ask AI:

def is_palindrome(s):
  
  cleaned_s = "".join(char.lower() for char in s if char.isalnum())

  return cleaned_s == cleaned_s[::-1]

print(f"'racecar': {is_palindrome('racecar')}")
print(f"'A man, a plan, a canal, Panama': {is_palindrome('A man, a plan, a canal, Panama')}")
print(f"'hello': {is_palindrome('hello')}")

