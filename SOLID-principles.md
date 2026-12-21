# SOLID Principles of Object-Oriented Design

## 1. Introduction

When a software project grows, its code can become difficult to understand, maintain, and update. SOLID principles help developers write clean, flexible, and maintainable code.

SOLID is a set of five object-oriented design principles.

SOLID stands for:

- **S** – Single Responsibility Principle
- **O** – Open-Closed Principle
- **L** – Liskov Substitution Principle
- **I** – Interface Segregation Principle
- **D** – Dependency Inversion Principle

## 2. Single Responsibility Principle (SRP)

**Definition:** A class should have only one responsibility and one reason to change.

A class should focus on doing one job instead of handling multiple tasks.

**Example:**

```java
class Employee {
    void saveEmployee() {
        System.out.println("Saving employee");
    }

    void generateReport() {
        System.out.println("Generating report");
    }
}
```

The above class handles two responsibilities. We can separate them into different classes.

```java
class EmployeeRepository {
    void saveEmployee() {
        System.out.println("Saving employee");
    }
}

class EmployeeReport {
    void generateReport() {
        System.out.println("Generating report");
    }
}
```

This makes the code easier to maintain.

## 3. Open-Closed Principle (OCP)

**Definition:** Classes should be open for extension but closed for modification.

We should be able to add new features without changing existing working code.

**Example:**

```java
interface Payment {
    void makePayment();
}

class UPIPayment implements Payment {
    public void makePayment() {
        System.out.println("UPI Payment");
    }
}

class CardPayment implements Payment {
    public void makePayment() {
        System.out.println("Card Payment");
    }
}
```

We can add new payment methods by creating new classes without modifying existing implementations.

## 4. Liskov Substitution Principle (LSP)

**Definition:** Child classes should be usable wherever their parent class is expected without breaking the program.

**Example:**

```java
class Bird {
    void eat() {
        System.out.println("Bird is eating");
    }
}

interface Flyable {
    void fly();
}

class Sparrow extends Bird implements Flyable {
    public void fly() {
        System.out.println("Sparrow is flying");
    }
}

class Penguin extends Bird {
    void swim() {
        System.out.println("Penguin is swimming");
    }
}
```

Here, a penguin is not forced to implement flying behavior. This makes the class design correct.

## 5. Interface Segregation Principle (ISP)

**Definition:** A class should not be forced to implement methods that it does not need.

Instead of creating one large interface, we should create smaller interfaces.

**Example:**

```java
interface Printer {
    void print();
}

interface Scanner {
    void scan();
}

class SimplePrinter implements Printer {
    public void print() {
        System.out.println("Printing document");
    }
}

class MultiFunctionPrinter implements Printer, Scanner {
    public void print() {
        System.out.println("Printing document");
    }

    public void scan() {
        System.out.println("Scanning document");
    }
}
```

Each class implements only the methods it needs.

## 6. Dependency Inversion Principle (DIP)

**Definition:** High-level classes should depend on interfaces instead of directly depending on specific classes.

**Example:**

```java
interface MessageService {
    void sendMessage();
}

class EmailService implements MessageService {
    public void sendMessage() {
        System.out.println("Sending Email");
    }
}

class Notification {
    private MessageService service;

    Notification(MessageService service) {
        this.service = service;
    }

    void sendNotification() {
        service.sendMessage();
    }
}
```

Here, `Notification` depends on an interface. We can replace the email service with another implementation easily.

## 7. Benefits of SOLID Principles

- Makes code easier to understand and maintain.
- Reduces dependencies between classes.
- Makes testing easier.
- Improves code reusability.
- Makes adding new features easier.

## 8. Conclusion

SOLID principles help developers write better object-oriented code. By following these five principles, we can reduce code complexity and make applications easier to maintain, test, and extend.

These principles are useful when working on existing projects because they help us identify design problems and improve the code structure.

## 9. References

1. DigitalOcean – [SOLID: The First Five Principles of Object-Oriented Design](https://www.digitalocean.com/community/conceptual_articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design)

2. YouTube – [SOLID Principles Playlist](https://www.youtube.com/playlist?list=PL6n9fhu94yhXjG1w2blMXUzyDrZ_eyOme)

3. Robert C. Martin – *Agile Software Development: Principles, Patterns, and Practices*, 2002.