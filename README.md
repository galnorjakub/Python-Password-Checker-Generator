[FINAL_PROJECT.py](https://github.com/user-attachments/files/35755344/FINAL_PROJECT.py)
# Python-Password-Checker-Generator

This python program checks the password and tells if it is weak or strong, then it asks user if they want to generate strong password and how many characters they want. Lastly, it asks user if they want to add additional characters.

CODE:

    import random 

    print("")
    print("----PASSWORD CHECKER AND GENERATOR----") #print the first message
    print("----IF USER INPUT IS NOT VALID, THE PROGRAM WILL STOP----") 
    print("----PLEASE FOLLOW AND READ THE INSTRUCTION CAREFULLY----")

    #list of all the characters, that should be used for password
    lower_case_letters = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z']
    upper_case_letters = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']
    numbers = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"]
    symbols = ['?', '$', '#', '@', '_', '%', '!', '&']

    #password rules definition
    def passwd_rules(): 
        print("")
        print("Rules for the strong password:")
        print("1. Use at least 12 characters")
        print("2. Use at least 1 upper case letter")
        print("3. Use at least 1 number")
        print("4. Use at least 1 symbol (?, $, #, @, _, %, !, &)")
        print("")

    print("")
    print("----PASSWORD CHECKER----") #print the password checker
    print("")
    your_password = input("Enter your password to check if it is strong: ") #ask user to enter their password

    #Password_Checker 
    def passwd_checker():
        if len(your_password) < 12:
            print("")
            print("WARNING: Your password is too short! Your password is " + str(len(your_password)) + " characters long") #displays warning + the lenght of the     password
            passwd_rules()
        elif not any(upper_case_letter in your_password for upper_case_letter in upper_case_letters):
            print("Your password does not have any upper case letters")
            passwd_rules()
        elif not any(str(number) in your_password for number in numbers):
            print("Your password does not include any numbers")
            passwd_rules()
        elif not any(symbol in your_password for symbol in symbols):
            print("Your password does not have any symbols")
            passwd_rules()
        else:
            print("Your password is strong")
    passwd_checker()

    print("----PASSWORD GENERATOR----") #Print password generator
    print("")

    def passwd_generator(): 
        question = input("Do you want to generate a strong password? (yes/no): ") #asks user if they want new generate password
            if question.lower() == "no": 
            return #skips the password generator function
        elif question.lower() == "yes":
            password_lenght = int(input("Enter the length you want for your password: "))
    
            while password_lenght < 12:
                passwd_rules()
                password_lenght = int(input("Enter the length you want for your password: ")) #while loop for len < 12
    
            password = [
                random.choice(lower_case_letters),
                random.choice(upper_case_letters),
                random.choice(numbers),
                random.choice(symbols),
            ] #takes atleast 1 symbol from each list to make sure the rules are followed

            for i in range(password_lenght - 4):
                 password.append(random.choice(lower_case_letters + upper_case_letters + numbers + symbols)) #chooses random choice from lists above and substracts 4 because we already chose 1 character from each list

            print("")
            print("Your new strong password is: " + "".join(password)) #join is to make the list into a string and print it out
            print("")
            addition = input("Do you wan to add additional characters to your new password? (yes/no): ")

                if addition.lower() == "no":    #additional symbols if function
                    return #skips the passwd_additional_symbols function
                elif addition.lower() == "yes":
                passwd_additional_symbols(password)
                  
        def passwd_additional_symbols(password): #additional number definition
        additional_characters = input("How many characters do you want to add? (1-10): ") #asks user how many additional characters they want to add
        while int(additional_characters) < 1 or int(additional_characters) > 10: #checks if user input valid number
            print("please enter valid number")
            additional_characters = input("How many characters do you want to add? (1-10): ")
        for x in range(int(additional_characters)): #adds additional characters to the password
            password.append(random.choice(lower_case_letters + upper_case_letters + numbers + symbols))
        print("")
        print("Your new password with additional characters is: " + "".join(password))
    
    passwd_generator() #runs passwd generator

    print("")
    print("----THANK YOU FOR USING THIS TOOL----") 
    print("")


