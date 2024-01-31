# ProcessKiller Script in FSC.Beauty

The ProcessKiller script is a practical example of how FSC.Beauty can be used to create utility scripts for everyday tasks. This script demonstrates the language's capability to interact with system processes, handle user input, and perform conditional operations. Let's break down the script to understand its functionality.

## Script Breakdown

```fsc
extern Title("ProcessKiller")

extern WriteLine("Welcome to ProcessKiller")
extern Write("Please enter the process name you want to get: ")

// Reading the process name from user input
text processName = extern ReadLine()

// Getting the process ID based on the provided name
number processId = extern GetProcessByName(processName, 0)

extern WriteLine(" ---------------- ")

// Constructing the confirmation question
text question = "Do you want to close this process? "
question = extern StrConcat(question, processName)

// Displaying the question
extern WriteLine(question)

// Reading the user's answer
text answer = extern ReadLine()

// Checking if the answer is 'yes'
var yes = "yes"
if answer == yes
    // If 'yes', kill the process
    extern ProcessKill(processId)
    extern WriteLine("Done!")
    extern Sleep(2000)

// Exiting the script
extern Exit(0)
```

### Key Elements of the Script

- **Process Name Input**: The script starts by asking the user to enter the name of the process they wish to terminate.
- **Process ID Retrieval**: `GetProcessByName` is used to fetch the process ID associated with the given name.
- **Confirmation**: The user is asked to confirm the termination of the process. The script uses `StrConcat` to construct the confirmation message dynamically.
- **Process Termination**: If the user confirms with 'yes', the script proceeds to terminate the process using `ProcessKill`.
- **Clean Exit**: After performing its function, the script gracefully exits.

### Practical Use

The ProcessKiller script is a great example of how FSC.Beauty can be utilized for creating simple yet powerful utility scripts. It showcases the language's ability to interact with system-level functions, manage user input, and implement basic logic flow. 

This script can be a handy tool for users who need a quick way to terminate processes without delving into more complex system tools. As with any script that interacts with system processes, it's important to use it cautiously to avoid unintended consequences.