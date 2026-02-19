# 1
# Modify your palindrome function to:

* Ignore spaces and punctuation.

* Be case-insensitive.

* Return the position where the string stops being a palindrome (if not one).

# 2
# After your first attempt, ask AI:


def is_palindrome(s):
    
    cleaned_s = "".join(char.lower() for char in s if char.isalnum())
    
    left = 0
    right = len(cleaned_s) - 1
    
    while left < right:
        if cleaned_s[left] != cleaned_s[right]:
            return f"not a palindrome. failed at index {left}"
        left += 1
        right -= 1
    
    return "it is a palindrome"


print(f"'racecar': {is_palindrome('racecar')}")
print(f"'A man, a plan, a canal, Panama': {is_palindrome('A man, a plan, a canal, Panama')}")
print(f"'hello': {is_palindrome('hello')}")


# Reflect on what AI added that you didn't consider initially.

* it uses two pointers (left and right) starting from the beginning and end of the string to compare characters while moving toward the center.