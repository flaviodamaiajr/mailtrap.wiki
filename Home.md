# 📬 Welcome to the Mailtrap wiki!
![Mailtrap for .NET](https://github.com/flaviodamaiajr/mailtrap/blob/main/.github/Mailtrap-Cover.png)

## 👨‍💻 How to use

### Add package

It's possible to add using **.NET CLI** or **Package Manager**.

#### .NET CLI

```
dotnet add package Mailtrap
```

#### Package Manager

```
PM> Install-Package Mailtrap
```

Check other alternatives on <a href="https://www.nuget.org/packages/Mailtrap/">NuGet.org</a>

## ℹ️ Requirements for new devs

Before starting your tests using Mailtrap you need to create an account on <a href="https://mailtrap.io" target="_blank">Mailtrap.io</a>

## 🤓  Let's code

#### Text only

```csharp
using Mailtrap.Source.Models;

var mailtrap = new MailtrapSender("your username", "your password");

var email = new Email(
    "to@mailtrap.io",
    "from@mailtrap.io",
    "Sending e-mail test using Mailtrap for .NET 📬",
    "Ahoooy! It really works! 😎");

mailtrap.Send(email);
```

#### HTML on body

```csharp
using Mailtrap.Source.Models;

var mailtrap = new MailtrapSender("6735933d9d9015", "335cbb2418df52");

var body = "<html>" +
           "<head>" +
           "<title>Mailtrap for .NET</title>" +
           "</head>" +
           "<body>" +
           "<h1>Ahoooy!</h1>" +
           "<p>It really works using HTML templates as well! 😎<p>" +
           "<p>Unleash your creativity<p>" +
           "</body>" +
           "</html>";

var email = new Email(
    "to@mailtrap.io",
    "from@mailtrap.io",
    "Sending e-mail test using Mailtrap for .NET 📬", 
    body,
    isBodyHtml: true);

mailtrap.Send(email);
```

