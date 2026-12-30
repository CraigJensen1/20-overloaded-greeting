# Lesson: 20: Overloaded Greeting

Cheat concern: medium

## Estimated time

~25 minutes

## Goal

Write two C# methods with the same name, one with a parameter and one without, and call both.

## Concepts

Method overloading, void methods, a string parameter, and how C# picks a method from the values in the call.

## Instructions (step by step)

Lesson: Overloaded Greeting. The student writes two C# methods with the same name, one with a parameter and one without, and call both.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Overloading. New idea: two methods may share a name when their parameters differ. C# looks at the values in the call to pick one. Show the line example. The methods go in the class, next to Main and not inside it: C# does not allow overloads inside Main.
3. The first version. The student writes Greet with no parameters. It prints the general greeting. void means that nothing is returned.
4. The second version. The student writes Greet with a name as its parameter. It prints a greeting with that name.
5. Call both. The student calls each version from Main. Ask which one runs for each call and how C# knows.
6. Explain it. Ask the student, in their own words, how C# knows which version to run.

Common mistakes: writing the methods inside Main, giving the second method another name, two versions with the same parameters, forgetting the parentheses in the call without a name, returning text from a void method.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Predict which version runs for each call before running the program, and say how you know. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Greet without a name**
   Student must show: A void method Greet with no parameters prints the general greeting.
3. **Greet with a name**
   Student must show: A second void method with the same name takes a string parameter and prints a greeting with that name.
4. **Call both versions**
   Student must show: Main calls each version, and the output shows both greetings.
5. **Explain it**
   Student must show: The student explains in their own words how C# knows which version to run.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 5
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 5 done · about 20 minutes left"
- After checkpoint 2: "Checkpoint 2 of 5 done · about 15 minutes left"
- After checkpoint 3: "Checkpoint 3 of 5 done · about 10 minutes left"
- After checkpoint 4: "Checkpoint 4 of 5 done · about 5 minutes left"
- After checkpoint 5: "Checkpoint 5 of 5 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Two methods, one name

```csharp
static void DrawLine() { Console.WriteLine("-----"); }
static void DrawLine(int count)
{
    Console.WriteLine(new string('-', count));
}
```

### The call decides which one runs

```csharp
DrawLine();
DrawLine(12);
```

### A void method with a text parameter

```csharp
static void PrintSign(string text)
{
    Console.WriteLine("[ " + text + " ]");
}
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
