# Standard's for Transmission

***

### Code Languages and Structure

Scripts can be written in C# or C++.  
_Please note, C++ is only for low-level entry, and should not be used unless explicit knowledge of what you are doing._

All scripts should be placed under the **Scripts** folder, and then placed in their own folder for specific purposes.  
- Examples are:
    - CharacterController
       - CharacterMove.cs
       - CharacterLook.cs
       - CharacterBob.cs


***
### Variables

Keep all variables as private.  
If they are needed to be shown in the inspector, use `[SerializeField]`  
If a variable must be public, please use a `get` and `private set` function  
Finally, every variable (if possible) must have a setting variable already.

**Examples:**

<pre>
private float exampleA = 1.0f; //private variable with pre-assigned number.
[SerializeField] private float exampleA = 1.0f; //private variable, that has been exposed to the Inspector, with a pre-assigned number.
public float Length { get; private set; } //public variable, but kept the setting of the said variable to private.
</pre>


***

### Naming Conventions

Camel Casing is encouraged for variables and Pascal Casing for functions.
Please also note, to keep variable names and function names as separate as possible, to avoid confusion.

**Examples:**

<pre>
private float lengthToTarget //camelCasing
private void LengthToTarget { } //PascalCasing
</pre>


***

### Bracketing and indenting

Keep indenting clear. If code is placed inside a function, indent it by 1, as well as indenting for loops, if statements, and so on.  
When using If statements, loops or any other kind of function that requires bracketing, please use Brackets, as well as placing them under the function. This keeps code readable for non-code users, as well as making the code easier to follow at a glance.  
Finally, if a function requires +6 inputs, place inputs below each other so that it's easier to read.

**Examples:**

<pre>
private void SetRotation() 
{
    int pointA = 0;
    int pointB = 10;
    bool isTrue = false;
    
    if(pointA < 2)
    {
        isTrue = true;
    }
    
    if(isTrue == true)
    {
        for(int i = 0, i < pointB, i++)
        {
            doWork(WorkerA, WorkerB, pointB, pointA, 
            isTrue, boolA, boolC, ref setPoints);
        }
    }
}
</pre>

***

### Commenting

Please comment as much as possible, explaining the why you are using a specific variable. This can be done last, but still please do it when cleaning up scripts and tests.
For larger sections of commenting, use the `/*` and `*/` to help.
Place all comments ABOVE the specific code.

**Examples:**

<pre>
private void SetRotation() 
{
    // Declaring variables
    int pointA = 0;
    int pointB = 10;
    // Initially set isTrue to false to avoid extra work.
    bool isTrue = false;
    
    /* If pointA is less than 2, then set isTrue to true.
       This will then feed into the functions lower, which
       will then iterate over pointB only if isTrue is set to true. */
    if(pointA < 2)
    {
        isTrue = true;
    }
}
</pre>