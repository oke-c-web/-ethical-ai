# Step 1 - Do it yourself

# 1. Write pseudocode for a function that checks if a string is a palindrom
 
 FUNCTION is _palindrome(text):

  text = text.lower()
  text = text with all spaces removed
  reverse = text [::-1]
 
  IF reverse == text:
     RETURN  true
  ELSE:
     RETURN false

# 2. Implement your solution in Python.

# 3. Test with examples like "racecar", "hello", and "A man a plan a canal Panama".

# 4. Add comments explaining your reasoning.

def is_palindrome(s):
  # Clean the string by removing spaces and converting to lowercase for a robust check
  cleaned_s = "".join(char.lower() for char in s if char.isalnum())

  # Compare the cleaned string with its reverse
  return cleaned_s == cleaned_s[::-1]

# Examples:
print(f"'racecar': {is_palindrome('racecar')}")
print(f"'A man, a plan, a canal, Panama': {is_palindrome('A man, a plan, a canal, Panama')}")
print(f"'hello': {is_palindrome('hello')}")
















