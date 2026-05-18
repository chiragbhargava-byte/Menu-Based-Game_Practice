# Menu-Based-Game_Practice
while True:
    print("\n===== Number Operations Menu =====")
    print("1. Reverse a Number")
    print("2. Check Palindrome")
    print("3. Count Digits")
    print("4. Sum of Digits")
    print("5. Factorial")
    print("6. Exit")

   user = int(input("Enter your choice: "))

   # Reverse a Number
   if user == 1:
       print("\n--- Reverse Number ---")

        num = int(input("Enter a number: "))
        original = num
        rev = 0

        while num > 0:
            last_digit = num % 10
            rev = rev * 10 + last_digit
            num //= 10

        print("Reversed number is:", rev)

    # Check Palindrome
    elif user == 2:
        print("\n--- Palindrome Check ---")

        num = int(input("Enter a number: "))
        original = num
        pal = 0

        while num > 0:
            last_digit = num % 10
            pal = pal * 10 + last_digit
            num //= 10

        if pal == original:
            print("YES, this is a palindrome number.")
        else:
            print("NO, this is not a palindrome number.")

    # Count Digits
    elif user == 3:
        print("\n--- Count Digits ---")

        num = int(input("Enter a number: "))
        count = 0

        while num > 0:
            count += 1
            num //= 10

        print("Count of digits is:", count)

    # Sum of Digits
    elif user == 4:
        print("\n--- Sum of Digits ---")

        num = int(input("Enter a number: "))
        total = 0

        while num > 0:
            last_digit = num % 10
            total += last_digit
            num //= 10

        print("Sum of digits is:", total)

    # Factorial
    elif user == 5:
        print("\n--- Factorial ---")

        num = int(input("Enter a number: "))
        fact = 1

        for i in range(1, num + 1):
            fact *= i

        print("Factorial of the number is:", fact)

    # Exit
    elif user == 6:
        print("\nThanks for using the program!")
        break

    # Invalid Input
    else:
        print("\nInvalid choice. Please try again.")

print("\n===== Operation Completed =====")
 
