# Blazor MultiColumn ComboBox Sample

A sample Blazor application demonstrating the [Blazor MultiColumn ComboBox](https://www.syncfusion.com/blazor-components/blazor-multicolumn-combobox) component with a multi-column layout for displaying complex data.

## Overview

The Blazor MultiColumn ComboBox component enables you to display data in a multi-column layout within a dropdown interface. Unlike a traditional single-column ComboBox, this component presents list items arranged in columns similar to a grid view, making it ideal for displaying complex data with multiple attributes.

This sample demonstrates:

- **Multi-column data display** with custom column templates
- **Employee data visualization** including photos, names, roles, departments, and more
- **Filtering capabilities** to search through employee records
- **Custom templates** for rich column content including images and nested information
- **Interactive selection** with pre-populated default values

## Features

- **Multi-column grid layout** - Display complex data across multiple columns, similar to a data grid within a dropdown
- **Custom column templates** - Rich content rendering with images, formatted text, and nested information
- **Real-time search & filtering** - Filter employee records by any column as you type
- **Responsive design** - Auto-scaling columns with configurable popup width to fit your layout
- **Data templates with icons** - Visual elements like employee photos and role icons for better UX
- **Two-level data display** - Primary names with secondary role information for contextual data
- **Pre-selected values** - Default selection support with data binding
- **Modern theme support** - Built-in Fluent2 theme with customizable styling
- **Interactive server rendering** - Full Blazor server-side interactivity and real-time updates
- **Production-ready** - Enterprise-grade Syncfusion component with comprehensive features

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## Run with Visual Studio

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`MultiColumnComboBoxSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `MultiColumnComboBoxSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

## References

**Documentation**: https://blazor.syncfusion.com/documentation/multicolumn-combobox/column#header-template

**Online examples**: https://blazor.syncfusion.com/demos/multicolumn-combobox/template?theme=fluent2