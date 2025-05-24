# SOLID

SOLID represents five fundamental principles that help create robust software architecture. It is an acronym:

* S - [SRP (Single Responsibility Principle)](#single-responsibility-principle)
* O - [OCP (Open/Closed Principle)](#open-closed-principle)
* L - [LSP (Liskov Substitution Principle)](#liskov-substitution-principle)
* I - [ISP (Interface Segregation Principle)](#interface-segregation-principle)
* D - [DIP (Dependency Inversion Principle)](#dependency-inversion-principle)

## Single Responsibility Principle

SRP states that a class should have only one responsibility.

### Problem

The `Customer` class's `Add` method handles both adding and error logging, violating SRP.

```csharp
public class Customer
{
    void Add()
    {
        try
        {
            // Adding logic
        }
        catch (Exception ex)
        {
            File.WriteAllText(@"C:\Error.txt", ex.ToString());
        }
    }
}
```

### Solution

Separate the logging logic into its own class.

```csharp
public class Customer
{
    void Add()
    {
        try
        {
            // Adding logic
        }
        catch (Exception ex)
        {
            FileLogger logger = new FileLogger();
            logger.Handle(ex.Message);
        }
    }
}

public class FileLogger
{
    public void Handle(string error)
    {
        File.WriteAllText(@"C:\Error.txt", error);
    }
}
```

## Open/Closed Principle

Classes should be open for extension but closed for modification.

### Problem

Adding a new merchant requires modifying the `switch` statement.

```csharp
public class Checkout
{
    public string Merchant { get; set; }

    public double CalculateShippingCost(double orderAmount)
    {
        double shippingCost = 0;
        switch (Merchant)
        {
            case "Flipkart":
                shippingCost = orderAmount + (orderAmount * 0.10);
                break;
            case "Amazon":
                shippingCost = orderAmount + (orderAmount * 0.05);
                break;
            default:
                break;
        }
        return shippingCost;
    }
}
```

### Solution

Use inheritance to extend functionality without modifying existing code.

```csharp
public class Checkout
{
    public virtual double CalculateShippingCost(double orderAmount)
    {
        return orderAmount;
    }
}

class Flipkart : Checkout
{
    public override double CalculateShippingCost(double orderAmount)
    {
        return orderAmount + (orderAmount * 0.10);
    }
}

class Amazon : Checkout
{
    public override double CalculateShippingCost(double orderAmount)
    {
        return orderAmount + (orderAmount * 0.05);
    }
}
```

## Liskov Substitution Principle

Derived classes must be substitutable for their base classes.

### Problem

`COD` does not need `CheckBalance` or `DeductAmount`, but is forced to implement them.

```csharp
abstract class Payment
{
    public abstract void CheckBalance();
    public abstract void DeductAmount();
    public abstract void ProcessTransaction();
}

class Paypal : Payment
{
    public override void CheckBalance()
    {
        Console.WriteLine("CheckBalance Method Called");
    }

    public override void DeductAmount()
    {
        Console.WriteLine("DeductAmount Method Called");
    }

    public override void ProcessTransaction()
    {
        Console.WriteLine("ProcessTransaction Method Called");
    }
}

class COD : Payment
{
    public override void CheckBalance()
    {
        throw new NotImplementedException();
    }

    public override void DeductAmount()
    {
        throw new NotImplementedException();
    }

    public override void ProcessTransaction()
    {
        Console.WriteLine("ProcessTransaction Method Called");
    }
}
```

### Solution

Use interfaces to separate responsibilities.

```csharp
interface IPaymentTransaction
{
    void ProcessTransaction();
}

interface IPaymentCheckBalance
{
    void CheckBalance();
    void DeductAmount();
}

class Paypal : IPaymentTransaction, IPaymentCheckBalance
{
    public void CheckBalance()
    {
        Console.WriteLine("CheckBalance Method Called");
    }

    public void DeductAmount()
    {
        Console.WriteLine("DeductAmount Method Called");
    }

    public void ProcessTransaction()
    {
        Console.WriteLine("ProcessTransaction Method Called");
    }
}

class COD : IPaymentTransaction
{
    public void ProcessTransaction()
    {
        Console.WriteLine("ProcessTransaction Method Called");
    }
}
```

## Interface Segregation Principle

Clients should not be forced to depend on interfaces they do not use.

### Problem

Adding new methods to an existing interface can force clients to implement unnecessary functionality.

```csharp
public interface ICustomer
{
    void Add();
    void Read(); // Adding read method to existing functionality is BAD
}
```

### Solution

Create separate interfaces for different functionalities.

```csharp
public interface ICustomer
{
    void Add();
}

public interface ICustomerRead : ICustomer
{
    void Read();
}

class Client : ICustomer, ICustomerRead
{
    public void Add()
    {
        Console.WriteLine("Add functionality");
    }

    public void Read()
    {
        Console.WriteLine("Read functionality");
    }
}
```

## Dependency Inversion Principle

High-level modules should depend on abstractions, not on concrete implementations.

### Problem

The `Customer` class is tightly coupled to `FileLogger`.

```csharp
public class Customer
{
    private IErrorHandling _errorHandling = new FileLogger(); // BAD
    
    public void Add()
    {
        try
        {
            // Adding logic
        }
        catch (Exception ex)
        {
            _errorHandling.Handle(ex.Message);
        }
    }
}

public interface IErrorHandling
{
    void Handle(string error);
}
public class FileLogger : IErrorHandling
{
    public void Handle(string error)
    {
        Console.WriteLine("file log");
    }
}
```

### Solution

Inject the logger dependency via the constructor.

```csharp
public class Customer
{
    private IErrorHandling _errorHandling;
    public Customer(IErrorHandling errorHandling)
    {
        _errorHandling = errorHandling;
    }
    public void Add()
    {
        try
        {
            // Adding logic
        }
        catch (Exception ex)
        {
            _errorHandling.Handle(ex.Message);
        }
    }
}

public interface IErrorHandling
{
    void Handle(string error);
}
public class FileLogger : IErrorHandling
{
    public void Handle(string error)
    {
        Console.WriteLine("file log");
    }
}

public class DBLogger : IErrorHandling
{
    public void Handle(string error)
    {
        Console.WriteLine("inserting to db");
    }
}
```

```csharp
static void Main(string[] args)
{
    Customer customer = new Customer(new FileLogger());
    customer.Add();
}
```
 
