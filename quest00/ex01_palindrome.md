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

def is_palindrome(text):

 # Convert to lowercase
  text = text.lower()

  # Convert to lowercase
  text = text.replace(" ", "")

  # Reverse the text
  reverse = text [::-1]

  # Check if palindrome
  if reverse == text:
     return True
  else:
     return False

# Example Usage:
str1 = "racecar"
str2 = "A man, a plan, a canal, Panama"
str3 = "hello"

print(f"'{str1}' is a palindrome: {is_palindrome(str1)}")
print(f"'{str2}' is a palindrome: {is_palindrome(str2)}")
print(f"'{str3}' is a palindrome: {is_palindrome(str3)}")

# Step 2 - Use AI to learn












