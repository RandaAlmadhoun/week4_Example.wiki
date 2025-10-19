# 🧩 Overview

This section explains how each major class and component in the Observer Pattern example works, and how they interact to form the complete design pattern.
The goal is to help you understand how code structure reflects the pattern’s roles and relationships.

# 🧱 Major Classes and Components
## 1. IObserver (Interface)

Defines a single method that all observers must implement.
```csharp
public interface IObserver
{
    void Update(string message);
}
```
Represents the Observer role in the pattern (also called Subscriber).

Any class that wants to receive updates from the subject must implement this interface.
## 2. Student (Concrete Observer)

Implements the IObserver interface and represents a subscriber that receives notifications.
```csharp
public class Student : IObserver
{
    public string Name { get; set; }

    public Student(string name)
    {
        Name = name;
    }

    public void Update(string message)
    {
        Console.WriteLine($"{Name} received: {message}");
    }
}
```
When the CoursePortal posts a new announcement, each registered Student object automatically receives the message.

## 3. CoursePortal (Subject / Publisher)

Acts as the Subject (Publisher) that notifies all registered observers (students).
```csharp
public class CoursePortal
{
    private IObserver[] observers = new IObserver[5];
    private int count = 0;

    public void Register(IObserver observer)
    {
        if (count < observers.Length)
        {
            observers[count] = observer;
            count++;
        }
    }

    public void Notify(string message)
    {
        for (int i = 0; i < count; i++)
        {
            observers[i].Update(message);
        }
    }
}
```
The CoursePortal keeps an array of observers and notifies all of them through the Notify() method.

It does not depend on any specific observer class — only on the IObserver interface.

