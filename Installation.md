# FSC.Beauty Installation Guide

Welcome to the installation guide for FSC.Beauty! This guide will walk you through the process of installing FSC.Beauty, whether you're looking to use it as a standalone executable or integrate it into your .NET application as a plugin. 

## Installing the Standalone Executable

### Prerequisites
- Ensure that **.NET 8** is installed on your system. FSC.Beauty requires .NET 8 to run correctly.

### Steps to Install
1. **Download the ZIP File**:
   - Go to the [FSC.Beauty GitHub Releases page](https://github.com/Fabian2000/FSC-Dirty/releases).
   - Download the ZIP file for your operating system (win-x64, osx-x64, or linux-x64).

2. **Unzip the File**:
   - Once downloaded, extract the contents of the ZIP file.

3. **Choose a Suitable Location**:
   - Move the unzipped FSC.Beauty application to a folder of your choice. This will be the location from where the application will run.

4. **Add to PATH**:
   - To easily run FSC.Beauty from anywhere in the command line, add the application's location to your system's PATH environment variable.

5. **Set as Default for `.bty` Files** (Optional):
   - It's recommended to use `.bty` as the file extension for FSC.Beauty scripts.
   - Right-click on any `.bty` file, select 'Open with', and then choose 'Look for another app on this PC'.
   - Navigate to the location where you placed `fsc.beauty.exe` and select it.
   - This sets FSC.Beauty as the default application for opening `.bty` files.

## Installing as a .NET Plugin

If you plan to use FSC.Beauty within a .NET application, you can easily add it as a package via NuGet.

### Steps to Install
1. **Open Your Project**:
   - Navigate to your .NET project directory.

2. **Add the NuGet Package**:
   - Run the following command in your terminal or command prompt:
     ```bash
     dotnet add package FSC-Beauty-Compile --version 1.0.1
     ```
   - This command adds the FSC.Beauty package to your project.

3. **Verify Installation**:
   - Ensure that the package was added successfully by checking your project's package reference list.

---

With these steps, you should have FSC.Beauty installed and ready to use, either as a standalone executable for scripting or integrated into your .NET project as a powerful plugin. Enjoy the simplicity and versatility of FSC.Beauty in your development workflow!