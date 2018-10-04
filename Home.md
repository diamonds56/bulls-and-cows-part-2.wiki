Welcome to the bulls-and-cows-part-2 wiki!
 
○ Your program code should be submitted as a single .cpp file.
Objectives
● Work with arrays.
● Iterate with arrays.
● Compare arrays.
Specifications

○ Test cases: provide additional test cases that people can use to ensure the
program is working correcting in all situations. When you provide a test case,
explain what requirement it demonstrates. You can put those as a response to
this bullet point. 
● Things to Consider:

■ How do you detect repeated digits in a user’s input?
■ How do you detect that a code is too long?
■ How do you compare values in two arrays?
■ How do you distinguish a bull from a cow?
Program
This homework will be done over two weeks in the fall and spring and one week during the summer.
Bulls and Cows is a guessing game where you try to guess a 'n' digit code. (Note: Each number in the code must be distinct.) When a number is guessed and a digit is in the correct location, then that is a bull. When a digit is in the number, but in the incorrect location, then that is a cow. So if a four digit code is 2894, and the user guesses 4698. Then that is "1 bull and 2 cows" because '9' is in the correct location and '4' and '8' are in the code but are currently in the wrong location. The guessing continues until the code is guessed in the correct order... "4 bulls"!
This website will give you a feel for the game.​http://www.mathsisfun.com/games/bulls-and-cows.html
To emulate our version, click on "Options" and select any 0-9 choice.
Requirements
Note: You adding to the code from last week to complete the game.
Program Flow (Part 1)
● Get the number of digits for the code.
○ Only accept inputs of 0, 3, 4, or 5. (Note: 0 is a ​cheat code​)
○ Repeat until a valid choice is input.
● Load array with code digits
○ If 0 is input as number of digits for the code:
(Note: This will allow TAs/autograding to enter a code to make testing easier. Since this is for testing purposes, you do not have to check these for correct input.)
■ Get code as a single integer (int).
Get the number of digits for the code. (Note: You need this so you can add a leading zero if needed, e.g. they type in 29 and you need to create 029.)
Extract individual digits from the single integer and put into the array for the code. Consider using ​integer division​ and ​modulus​.
○ Else randomly create a valid code. (i.e. number of digits was 3, 4 or 5)
■ Load array with the ​required number​ of random digits ensuring there are
no duplicates​.
● Regardless of the method you used to create the code (entered from keyboard or randomly generated), ​output the code to be guessed.​ (This is purely to help with auto-grading. Of course in a published game you would not output the code.)
Program Flow (Part 2)
● Get guess as a single integer (int).
○ Extract single digits from the single integer and put in an array for the guess. ■ If not enough digits, assume the missing digits to the left are zero.
● For example: For a 3 digit code, 35 is the same as 0-3-5 where zero is the first digit. For a 4 digit code, 35 is the same as 0-0-3-5.
■ Ensure the guess is a valid guess!
● If it is invalid, report why the guess is not good and get it again.
● Invalid
○ More digits than the number of digits in the code.
○ Digits are repeated.
● If both problems occur, only report that the code has too many
digits.
● Determine the status of the guess, i.e. bulls and cows.
○ Count the number of bulls and cows by comparing the array for the guess with the array for the code.
■ Report the bulls and cows on separate lines
x​ bulls
y​ cows
Where ​x​ is the number of bulls you counted and ​y​ is the number of cows.
Note that even if you have only one bull or cow, you still output the plural
word bulls or cows.
○ When the guess matches the code (i.e. all bulls), output the result as shown in
the sample run. Be sure to include a leading zero when outputting the correct guess if it has one. E.g. 0-2-3 and not 2-3.
Code
● Use this ​starting code​.
○ The first line of the main function must be left at the beginning along with the #includes needed for the things on that line. If you remove or change it, you will likely lose points for 3 test cases worth 6 points.
○ If you are using the Eclipse, and are getting editor errors such as undefined symbol duration_cast, the following should fix that in Eclipse: https://docs.google.com/document/d/1-bUorwXPfSuJCYP9Z0nNcDtcYBxbw6nO FhNPWD-0Rmk
○ If you’re having problems accessing the link above, you can copy from here:
      #include <iostream> #include <cstdlib> #include <chrono>
using namespace std;
int main() { srand(std::chrono::duration_cast<std::chrono::milliseconds>
(std::chrono::system_clock::now().time_since_epoch()).count()%2000000000); // needed to autograde some test cases in Mimir
}
 ● The code and guess must each be stored in an array of ints.
● Follow formatting as demonstrated in the "Sample Runs" below.
● You cannot use string comparisons.
● Even though we only have require the program to work with codes of 3, 4 or 5 digits, your program should be easy to modify and scale to 2 - 9 digits.
● Do not use functions to find something that you could do by iterating through the array yourself. E.g. Do not use something like .find() instead of practicing iterating through a compound data structure (i.e. array) element by element and determining if there is a match during the iteration.
Note: Be sure to match the output of the sample runs.

**Sample Runs**
This is not complete testing!
Enter number of digits in code (3, 4 or 5): 0 Enter code: 2894
Enter number of digits in code: 4
Number to guess: 2-8-9-4​↵
Enter Guess: 5555
Each number must be different.​↵ Enter Guess: 59
Each number must be different.​↵ Enter Guess: 12345
You can only enter 4 digits.​↵ Enter Guess: 112233
You can only enter 4 digits.​↵ Enter Guess: 4698
1 bulls​↵
2 cows​↵
Enter Guess: 9687
0 bulls​↵
2 cows​↵
Enter Guess: 2894
4 bulls... 2-8-9-4 is correct!​↵
Enter number of digits in code (3, 4 or 5): 0 Enter code: 29
Enter number of digits in code: 3
Number to guess: 0-2-9​↵
Enter Guess: 89
2 bulls​↵
0 cows​↵
Enter Guess: 29
3 bulls... 0-2-9 is correct!​↵
Enter number of digits in code (3, 4 or 5): 5 Number to guess: 4-6-9-7-3​↵

Enter Guess: 49763
2 bulls​↵
3 cows​↵
Enter Guess: 46973
5 bulls... 4-6-9-7-3 is correct!​↵
