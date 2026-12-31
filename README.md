# Stock Management System

A desktop application for tracking products and stock, built with C#, Windows Forms and SQL Server.

## Features

- Add, list, update and delete products
- Search by product name or category
- Sell a product and decrease its stock automatically
- Input checks for required fields, stock and price
- Parameterized SQL queries, which protect against SQL injection

## Technologies

- C# and Windows Forms
- SQL Server and ADO.NET

## Run it

1. Run `SQL_StokTakip.sql` in SQL Server Management Studio. It creates the database with sample products.
   **Note:** running it again deletes the existing product table.
2. Open `StokTakipSistemi.sln` in Visual Studio on Windows.
3. If needed, change `baglantiMetni` in `Form1.cs`. The default is:

```text
Data Source=.\SQLEXPRESS;Initial Catalog=StokTakipDB;Integrated Security=True
```

4. Press `F5`.

The interface is in Turkish.

## Related project

[AI Stock Assistant](https://github.com/YAVUZGUR/ai-stock-assistant) answers stock questions in plain language with an LLM.
