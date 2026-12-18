--------------------------------------------------------------------------------
                     VEE (VEE'S LANGUAGE) v0.0.1 — USER GUIDE
--------------------------------------------------------------------------------
Vee is in the dist folder; just wanted to mention this for those who don't know.

Vee is a simple, human-readable programming language with its own lightweight
dark-themed desktop editor and interpreter.

Files written in Vee use the .vee extension.

--------------------------------------------------------------------------------
1. GETTING STARTED & SHORTCUTS
--------------------------------------------------------------------------------
Run your code:      Click "Run"
Stop timed loop:    Click "Stop"
Save .vee file:     Click "Save" or press Ctrl + S
Open .vee file:     Click "Open" or press Ctrl + O
Select all code:    Ctrl + A
Indent / Unindent:  Tab / Shift + Tab

--------------------------------------------------------------------------------
2. COMMENTS
--------------------------------------------------------------------------------
Use '#' to write single-line or inline comments. Everything after '#' is
ignored by the interpreter (unless '#' is inside double quotes).

Example:
    # This is a comment
    x = 10  # Inline comment
    output("Item #1")  # Prints: Item #1

--------------------------------------------------------------------------------
3. OUTPUT & TEXT FORMATTING
--------------------------------------------------------------------------------
Use output(...) to print text, numbers, variables, and math expressions.

  * Strings must be enclosed in double quotes: "Hello, World!"
  * Use ';' inside strings to start a new line.
  * Use '{/...}' to print text literally without evaluating ';' or math.
  * Use '+' to combine strings, numbers, booleans, and ranges.

Examples:
    output("Hello, World!")
    output("First line; Second line")
    output("Literal text: {/1 + 2; not a newline}")
    output("Score: " + 100)

--------------------------------------------------------------------------------
4. VARIABLES & THE 'value' KEYWORD
--------------------------------------------------------------------------------
Variables are dynamically typed (numbers, strings, booleans: true / false) and
case-insensitive (x and X refer to the same variable).

  * Assign a variable:        x = 5
  * Update variable value:    x value = 10
  * Math update in place:     x value + 5   (supports +, -, *, /, %)
  * Read current value:       output(x value)  or  output(x)

Examples:
    name = "Alex"
    score = 10
    score value + 5
    output(name + ": " + score value)   # Prints: Alex: 15

--------------------------------------------------------------------------------
5. REACTIVE LINKS ('for ... value = ...')
--------------------------------------------------------------------------------
You can dynamically link one variable to another variable or formula using
'for <var> value = <expression>'. Whenever the source changes, the linked
variable updates automatically. Assigning directly to the linked variable later
breaks the link.

Example:
    x = 5
    s = 10
    for x value = s
    output(x value)    # Prints: 10
    s = 42
    output(x value)    # Prints: 42

--------------------------------------------------------------------------------
6. RANGES ('..')
--------------------------------------------------------------------------------
Use '..' between two numbers or variables to generate a comma-separated
sequence (ascending or descending).

Examples:
    output(1..5)       # Prints: 1, 2, 3, 4, 5
    output(5..1)       # Prints: 5, 4, 3, 2, 1
    a = 1
    b = 4
    output(a..b)       # Prints: 1, 2, 3, 4

--------------------------------------------------------------------------------
7. CONDITIONALS ('if' / 'else' / 'end')
--------------------------------------------------------------------------------
Conditional blocks start with 'if <condition>', can have unlimited 'else' or
'else <condition>' branches, and must close with 'end'.

IMPORTANT RULES:
  * All actions inside 'if' and 'else' MUST be indented with 1 Tab (4 spaces).
  * Use '==' for equality comparison (single '=' is for assignment only).
  * Supported operators: ==, !=, >, <, >=, <=
  * Use ',' (comma) as logical AND when checking multiple values at once.

Examples:
    x = 15
    if x % 15 == 0
        output("FizzBuzz")
    else x % 3 == 0
        output("Fizz")
    else x % 5, 3 != 0
        output(x)
    else
        output("Other")
    end

--------------------------------------------------------------------------------
8. LOOPS ('repeat'), COUNTERS & TEMPO
--------------------------------------------------------------------------------
Vee supports fixed loops, target loops, and real-time timed loops.

A. Count to a target value ('to'):
    repeat output(1;) to 5          # Prints 1 to 5, each on a new line
    repeat output(1) to 5           # Prints: 1 2 3 4 5
    repeat output({/;}) to 10       # Prints ';' 10 times

B. Repeat a fixed number of times ('times'):
    repeat output("Hi") 3 times     # Prints: Hi Hi Hi

C. Real-Time Tempo ('N/Ts', 'N/Tm', 'N/Th', 'N/Td'):
    Control execution speed with <count>/<period><unit>:
      s = seconds, m = minutes, h = hours, d = days
      Both '.' and ',' are supported for decimals (e.g., 1/0.5s or 1/0,5s).

    Examples:
      1/1s   = 1 time per second
      2/1s   = 2 times per second (every 0.5s)
      1/2s   = 1 time every 2 seconds
      1/0,5s = 1 time every 0.5 seconds
      1/1m   = 1 time per minute

    repeat output("Tick") 1/1s times

D. Loop Control ('repeat value', 'no repeat', 'repeat'):
    Place an 'if ... end' block immediately after a 'repeat' line to check
    conditions on every step:
      * 'repeat value' holds the current iteration number (1, 2, 3...).
      * 'no repeat' stops the loop immediately.
      * 'repeat' continues to the next iteration.

    Example:
      repeat output(1) 1/1s times
      if repeat value == 5
          no repeat
      else repeat value == 3
          output("Halfway!")
      else repeat value < 5
          repeat
      end

--------------------------------------------------------------------------------
9. COMPLETE EXAMPLE: FIZZBUZZ IN VEE
--------------------------------------------------------------------------------
# FizzBuzz in Vee
x = 1
repeat x value + 1 to 100
if x % 15 == 0
    output("FizzBuzz")
else x % 3 == 0
    output("Fizz")
else x % 5 == 0
    output("Buzz")
else x % 5, 3 != 0
    output(x)
end

--------------------------------------------------------------------------------
I made this language just for fun. So there might be errors, and this is its
very earliest version. (v0.0.1, lol)
--------------------------------------------------------------------------------
