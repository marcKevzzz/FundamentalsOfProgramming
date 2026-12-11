# BasicProgrammingLanguage

Run C# programming exercises locally on Windows. The project covers input and output, conditionals, loops, arrays, and sample CRUD apps.

[Try the live demo](https://programmingfundamentals.runasp.net/)

## 1. Download and extract the ZIP

1. Open the [BasicProgrammingLanguage GitHub repository](https://github.com/marcKevzzz/BasicProgrammingLanguage).
2. Select **Code → Download ZIP**.
3. In **Downloads**, right-click the ZIP file and select **Extract All**.
4. Open the extracted `BasicProgrammingLanguage-main` folder containing the `.slnx` solution file and the application subfolder.
5. Click the File Explorer address bar, type `powershell`, and press **Enter**.

## 2. Install the .NET 10 SDK

Install the [.NET 10 SDK for Windows](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Reopen PowerShell in the extracted folder and confirm that a `10.0.x` SDK is listed.

```powershell
dotnet --list-sdks
```

The app uses in-memory storage and comes with sample data. No database setup is required.

## 3. Run the application

From the folder containing the `.slnx` file, run the following commands.

```powershell
$project = '.\DELMUNDOMARCKEVIN_241639_FUNDAMENTAL_OF_PROGRAMMING'
dotnet run --project $project --launch-profile http
```

When the terminal shows that the app is listening, open [http://localhost:5212](http://localhost:5212). Keep PowerShell open while you use the app. Press **Ctrl+C** to stop it.

## 4. Try an exercise

From the home page, select **Arrays → Bubble Sort**. To work with sample records, open **Library** or **Attendance**. Changes to records reset when the app restarts.

## Troubleshooting

- **PowerShell cannot find the project.** Run `Get-ChildItem` and confirm that the application subfolder is listed. If it is missing, reopen PowerShell from the folder containing the `.slnx` file.
- **The browser cannot connect.** Check the terminal for build errors and use the listening address it displays.
