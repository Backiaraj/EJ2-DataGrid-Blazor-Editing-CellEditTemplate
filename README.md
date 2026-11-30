# Blazor DataGrid Cell Edit Template

This example shows how to render custom component for particular column in [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) component.

## Overview

This sample application demonstrates the power of `EditTemplate` feature for the Blazor DataGrid. It provides a real-world example of an orders management grid where the shipping city is edited using a custom dropdown component instead of the default text input.

The project includes:

- A responsive **DataGrid** with sample order data
- **Inline editing** with custom cell edit templates
- A **dropdown selector** for the ShipCity column
- Complete order details model with typed properties

## Features

- **Custom Cell Editors**: Use the `EditTemplate` component to add custom controls for specific columns
- **Inline Editing**: Edit records directly in the grid with Add, Edit, Delete, and Cancel actions
- **Data Binding**: Strongly-typed model binding with `ModelType` parameter
- **Paging**: Built-in pagination support (5 records per page)
- **Context Access**: Access row data within templates using the implicit `context` parameter

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`DataGridEditingSample.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `DataGridEditingSample.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**: https://help.syncfusion.com/grid-sdk/blazor/data-grid/edit-types#render-custom-cell-editors

**Online example**: https://blazor.syncfusion.com/demos/datagrid/inline-editing?theme=fluent2