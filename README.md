# 🧮 Smart Calculator – ASP.NET MVC

![ASP.NET](https://img.shields.io/badge/ASP.NET-MVC-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-.NET%20Framework-239120)
![jQuery](https://img.shields.io/badge/jQuery-Library-0769AD?logo=jquery&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91)

A web-based calculator built with **ASP.NET MVC** and **C#**, offering a simple, interactive interface for mathematical calculations.

## 📸 Screenshots

![Smart Calculator home screen](Screenshots/Smart%20Calculator.png)

## 📖 About the Project

Smart Calculator demonstrates ASP.NET MVC concepts, form handling, controller actions and server-side calculation logic. Users enter a mathematical expression and get the result through an easy-to-use interface.

## ✨ Key Features

- ➕ Addition, subtraction, multiplication and division
- 💯 Percentage and decimal calculations
- ⌫ Clear and Backspace functionality
- ➖ Positive and negative number operations
- 🖥️ Interactive calculator interface
- ⚙️ Server-side processing with MVC controller actions

## 🛠️ Technologies Used

| Category | Technology |
|----------|------------|
| Backend | C#, ASP.NET MVC |
| Frontend | HTML5, CSS3, JavaScript |
| Library | jQuery |
| IDE | Microsoft Visual Studio |

## 🔄 Application Workflow

1. The user enters an expression using the calculator interface.
2. The expression is submitted through an MVC form.
3. `CalculatorController` receives the input.
4. The calculation logic processes the expression.
5. The result is displayed in the calculator view.

## 📂 Project Structure

```
SmartCalculator/
│
├── Controllers/
│   └── CalculatorController.cs
├── Views/
│   └── Calculator/
│       └── Index.cshtml
├── Content/
│   └── Calculator.css
├── Scripts/
├── Web.config
├── Global.asax
└── README.md
```

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/vinoddive5/SmartCalculator.git
   ```
2. Open the solution in **Microsoft Visual Studio**.
3. Restore NuGet packages.
4. Press **F5** to run the project.
5. If the calculator doesn't open automatically, go to `/Calculator` in the browser.

## 🧠 Concepts Implemented

- ASP.NET MVC architecture
- Controller and View interaction
- HTML Helper `BeginForm()`
- Form submission using HTTP POST
- `ViewBag` for passing data
- String manipulation
- Mathematical operations
- CSS styling and layout design

## 🎓 Learning Outcomes

Through this project, I gained practical experience in developing web applications using ASP.NET MVC. I improved my understanding of MVC architecture, handling form submissions, passing data between controllers and views, and implementing calculation logic in C#.

## 🔮 Future Enhancements

- [ ] Add calculation history
- [ ] Improve expression validation and error handling
- [ ] Add keyboard input support
- [ ] Enhance the user interface with more features

## 👨‍💻 Author

**Vinod Dive**
Aspiring .NET Full Stack Developer
GitHub: [@vinoddive5](https://github.com/vinoddive5)

---

⭐ This project was developed as part of my practical learning journey in C# and ASP.NET MVC.
