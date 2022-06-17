### When creating a function, is it better to receive single parameters or to pass an object with the required data?

A general rule of thumb is to create functions that receive primitive data types as parameters. This way whoever is calling the function doesn't need to know about any objects and this helps to keep loose coupling because the connection between the calling module and the function is obvious and visible. This also allows the function to be reutilized easily.

On the other hand, one could argue that if we need to add an extra parameter, then we need to go everywhere the function is being called and add a new parameter. If we were using an object, and supposing the object has the new required data by the function available, we just need to modify the body of the function. Mmm... seems something to ponder...

Let's see, suppose that we have a function that calculates the vacation days for an employee using the hired_date and the position.
Using primitive types:
`public int CalculateVacationDays(DateTime hiringDate, string position)`

Using object:
`public int CalculateVacationDays(Employee employee)`

If an employee object is available calling the function is trivial:
Using object:
```
Employee employee = GetEmployee();
CalculateVacationDays(employee);
```

Using primitive types:
```
Employee employee = GetEmployee();
CalculateVacationDays(employee.hiringDate, employee.position);
```

Now, let's say we need to call that function from somewhere where the employee object is not available:
Using object:
```
public void SomeOtherFunction(DateTime hiringDate, string jobPosition /* other parameters */) {
    Employee employee = new Employee();
    employee.hiringDate = hiringDate
    employee.position = jobPosition;
    CalculateVacationDays(employee);
}
```

Using primitive types:
```
public void SomeOtherFunction(DateTime hiringDate, string jobPosition /* other parameters */) {
    CalculateVacationDays(hiringDate, jobPosition);
}
```

I think having to create an employee object just to use that function is something that definitely I want to avoid: it's ugly, it increases coupling so the complexity also increases. Having to create an employee also means that you have to go to the details of the `CalculateVacationsDays` and see what data from the employee the function is using.
So, I think is better to use primitive types, and if a new parameter is needed then go everywhere where the function is called.
If we need to add a new parameter, it's possible anyway that the employee object doesn't have it, so we would need to go everywhere where the function is called and modify it (the same the happens when you want to add a new parameter and the method uses primitive types), so it seems you can the bad part without the good parts when passing objects.

Another thing we could argue is by using an object we can make validations inside the `CalculateVacationsDays` like ensuring the employee is not null or so. That sounds like something to consider, but I think that exceptions should be handled separately. And that's something I don't have very clear yet... What I know is that the architecture definition should specify where (at what layer) the exceptions and validations are going to be handled.