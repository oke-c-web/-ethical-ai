# Step 1 - Do it yourself

# 1. Write pseudocode for a function that checks if a string is a palindrome.

FUNCTION is_palindrome(s):
    # Step 1. Clean the string
    SET cleaned_s TO empty string
    FOR each character c IN s:
        IF c is a letter or number:
            APPEND lowercase of c TO cleaned_s

    # Step 2. Check if cleaned string is equal to its reverse
    IF cleaned_s is equal to reverse of cleaned_s:
        RETURN True
    ELSE:
        RETURN False
        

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

# Step 3 - Reflection

# What did you learn from solving it before asking AI?
* I learn what pseudocode for a function that checks if a string is a palindrome looks like.

# How is your understanding different now?
*it whet deeper on time complexity work

# Could you now write similar functions (e.g., reverse a string) without help?
* Yes i can write it without help.























