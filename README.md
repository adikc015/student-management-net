<h1 align="center">Student Management System</h1>
<h4 align="center">A simple console based DBMS project to handle <strong>CRUD</strong> operations.</h4>


## About

This is a console-based Student Management System, which is a simple application designed to manage student records, including creating, updating, and deleting student information. Additionally, it allows for the assignment of courses to students, inserting student marks, calculating GPA, and viewing available courses and departments.

### Key functionalities of this Student Management System include:

1. **Create Student**: Users can input a student's ID, first name, last name, date of birth, and department ID to create a new student record in the database.

2. **Show Students**: This function retrieves and displays a list of all students stored in the database, including their basic information like name, date of birth, and department ID.

3. **Update Student**: Users can update the information of an existing student by providing their ID and modifying their first name, last name, date of birth, and department ID.

4. **Delete Student**: Allows the removal of a student record by specifying the student's ID.

5. **Add Course to Student**: This feature allows users to assign courses to students by selecting a student's ID and a course ID from a list of available courses.

6. **Insert Marks and Calculate GPA**: Users can enter marks for a student in a specific course, and the system will automatically calculate the GPA based on the provided marks.

7. **Search Student**: This function allows users to search for a specific student by their ID and displays detailed information about the student, including the courses they are enrolled in and their corresponding grades.

8. **View Courses and Departments**: Users can view a list of available courses and departments, and they can also insert new courses and departments.

The code interacts with a SQL Server database using SQL commands for data retrieval, insertion, updating, and deletion. It includes error handling to provide feedback on the success or failure of database operations.

Overall, this Student Management System serves as a basic tool for managing student information and academic records, making it useful for educational institutions or organizations that require a straightforward means of handling student data. Further improvements could include enhanced user interface features and additional functionalities like grade reporting, student enrollment management, and data analytics.

## Dependencies

- C#
- .NET SDK (7.0.403)
- Microsoft SQL Server (SQL Express 2022)
- Microsoft Data.SqlClient (5.1.2)


## How to use

1. Clone the repository
2. Create Database _or_ Import Database from backup
3. Open the project in Visual Studio Code
4. Install C# Dev Kit
5. Run the project

>[!Note]
>You can also use Visual Studio _or_ your favorite IDE to run this project.

## Error Handling

The code interacts with a SQLite database using SQL commands for data retrieval, insertion, updating, and deletion. It includes error handling to provide feedback on the success or failure of database operations.
  All packages will be restored in the project root folder.
- **Microsoft.Data.SqlClient** _error_  
  If packages are not restored automatically, then run `dotnet restore` _or_
  Download the `Microsoft.Data.SqlClient` package from `https://www.nuget.org/packages/Microsoft.Data.SqlClient` _or_ from the `terminal`, run `dotnet add package Microsoft.Data.SqlClient`.
 C#
 .NET SDK (7.0 or later)
 Microsoft.Data.Sqlite (the project references this package; it will be restored on build)
 (Optional) sqlite3 CLI for inspecting the database file
    localhost ip-----OR----enable any existing ip from SQL
    Server (2022) Configuration manager\SQL Server Network
 1. Clone the repository
 2. Open the project in Visual Studio Code (or your preferred IDE)
 3. Restore packages and build the project:

 ```powershell
 cd "StudentManagementSystem/StudentManagementSystem"
 dotnet restore
 dotnet build
 ```

 4. Run the project. On first run the application will create a SQLite file named `student.db` in the current working directory (this is the directory you run the app from):

 ```powershell
 dotnet run
 ```

 5. Seed data (optional): use the app menus to insert departments and courses so you can add students to departments:

 - From the app main menu choose `9` (View departments) then `1` to insert a new department.
 - Choose `8` (View courses) then `1` to insert a new course.

 Alternatively, if you prefer to use the sqlite3 CLI you can open the file and run SQL directly:

 ```powershell
 sqlite3 student.db
 .tables
 PRAGMA foreign_keys = ON;
 -- then run INSERT statements as needed
 ```
    ```
    _OR_
    Change `connectionString` in `Program.cs` file.  

    ```cs
 - Be patient. Wait for all packages to be restored.  
   Run `dotnet restore` if packages are not restored automatically.

 - If you see missing package errors for SQLite, install it with:

 ```powershell
 dotnet add package Microsoft.Data.Sqlite
 ```

 - Database file (`student.db`) notes:
   - The app will create `student.db` the first time you run it in the working directory.
   - To reset the database remove the file and run the app again:

 ```powershell
 Remove-Item -LiteralPath "student.db" -Force
 # or on Unix/macOS: rm student.db
 ```

 - If you need to change the filename or location, edit the `connectionString` value in `Program.cs`. By default it is:

 ```csharp
 private static readonly string connectionString = "Data Source=student.db";
 ```

 The application enables SQLite foreign key enforcement on each connection (PRAGMA foreign_keys = ON) and will create the required tables automatically if they are missing.
