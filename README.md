* Python Exception Handling aur File Handling

--> Part 1: Exception Handling

>  Exception kya hota hai?
-->ogram execute hote waqt agar koi error aata hai aur uski wajah se program ka normal flow ruk jata hai, to us error ko Exception kehte hain.

Example:

print(10 / 0)

Output:

ZeroDivisionError: division by zero

* Common Exceptions in Python

Exception Kab aata hai? Example

 ->   ZeroDivisionError Kisi number ko zero se 10 / 0 divide karne par
 ->   TypeError Incompatible data types "Hello" + 5 par operation karne par
 ->   ValueError Data type sahi ho, int("abc") lekin value invalid ho
 ->   NameError Aisa variable use karne print(x) par jo define nahi hai
 ->   IndexError List mein available [10, 20][5] range se bahar index access karne par
 ->   KeyError Dictionary mein aisi {"name": "Aman"}["age"] key access karne par jo exist nahi karti


* Exception Handling kya hai?
--> Exception Handling ka use program mein aane wale errors ko handle karne ke liye hota hai, taaki program achanak crash na ho.

--> Python mein exception handle karne ke liye mainly try aur except blocks use hote hain.

. try: Is block mein woh code likhte hain jahan exception aane ki possibility ho.
. except: Agar try block mein exception aata hai, to matching except block execute hota hai.

1 --> try-except
2 --> try-except-else
3 --> try-except-finally
4 --> try-except-else-finally



. try-except Exception ko catch aur handle karna.

. try-except-else Success hone par extra code chalana.

. try-except-finally Exception ke baad bhi cleanup code chalana.


-----------------------------------------------------------------------------------------------------------------------------------------


1.  raise Keyword
--> Raise is used to manually trigger exceptions in Python.

--> It is useful for custom error messages and validations.

      [  raise ExceptionType("Custom error message")  ]

--> raise keyword ka use Python mein manually exception generate karne ke liye hota hai.

--> Jab kisi condition ke true hone par aap khud error dena chahte hain, tab raise use kar sakte hain.


-----------------------------------------------------------------------------------------------------------------------------------------


2.  assert Keyword
--> assert is used for debugging by checking conditions.

--> If the condition is False, it raises an AssertionError.

      [ assert condition, "Error message (optional)"  ]

--> assert keyword ka use kisi condition ko check karne ke liye hota hai. Yeh debugging aur assumptions validate karne mein helpful hai.

--> Agar condition True hai, to program aage execute hota hai. Agar condition False hai, to Python AssertionError raise karta hai.



* raise → Manually triggers exceptions.

* assert → Debugging tool to validate conditions.

* raise is used for handling runtime errors, while assert is for debugging.