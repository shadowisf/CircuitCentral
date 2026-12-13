# ⚡ CircuitCentral

A Windows desktop app for running a small electronics shop, built with C# WinForms and SQL Server.

Customers register, browse the product catalog, fill a cart and place orders. The shop admin manages everything behind it: customers, staff, suppliers, products, and the status and payment of every order.

![CircuitCentral](https://github.com/shadowisf/CircuitCentral/assets/97739695/79e29d50-e889-43cf-846f-2726add067a7)

<br>

## What each user can do

Everyone starts at the **Login** screen. New customers click through to **Register** (name, email, password, phone and address).

### Customer

- **Products:** browse the catalog with pictures, prices and descriptions, and search it.
- **Orders → create orders:** add products to a cart (adding one twice raises the quantity), remove items, pick a payment method (cash, card or bank) and place the order. New orders start as `pending`.
- **Orders → manage orders:** see their own past orders, read-only.

### Admin

The admin sees every screen, with add, update, delete, clear, refresh and search on each.

| Screen        | What it's for                                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Customers** | Customer accounts and their addresses. A customer with orders can't be deleted.                                                                     |
| **Staff**     | Staff records with a department (sales & marketing, customer support, operations & logistics, technology & IT, product management).                 |
| **Suppliers** | Supplier contact details and addresses.                                                                                                             |
| **Products**  | Name, category, description, price in AED, stock, supplier and picture. The picture is a web link or a local file picked with **Upload Local Image**. |
| **Orders**    | Place orders for any customer, or change an order's customer, date, status, payment method and payment status. Deleting an order also deletes its items and transaction. |

Order status is one of `pending`, `dispatched`, `delivered`, `cancelled` or `COMPLETED`. Payment (transaction) status is `pending`, `success` or `failed`.

<br>

## Tech stack

| Part     | What                                                       |
| -------- | ---------------------------------------------------------- |
| App      | C#, Windows Forms, .NET 8 (`net8.0-windows`)               |
| Database | Microsoft SQL Server, through `System.Data.SqlClient` 4.8.6 |
| IDE      | Visual Studio                                              |

```
CircuitCentral/
├─ CircuitCentral.sln
├─ SQL QUERY.txt                       # creates the database and adds sample data
└─ e-commerce management system/
   ├─ CircuitCentral.csproj
   ├─ Program.cs                       # entry point, connection string, admin login, shared helpers
   ├─ Login.cs / Register.cs
   ├─ Product.cs                       # product catalog and management
   ├─ Order.cs                         # cart, ordering and order management
   ├─ Customer.cs / Staff.cs / Supplier.cs
   ├─ Transaction.cs                   # unfinished, left out of the build
   └─ Properties/
```

Each screen is a form (`*.cs` for the logic, `*.Designer.cs` for the layout). `Function` in `Program.cs` holds the code the forms share: the connection string, creating addresses, orders and transactions, loading tables, and switching between forms.

### Data model

| Table           | Holds                                                         | IDs start at |
| --------------- | ------------------------------------------------------------- | ------------ |
| `Address`       | Street, city, postal code, country for customers, staff and suppliers | 1     |
| `Customer`      | Customer accounts                                             | 1000         |
| `Staff`         | Staff members and their department                            | 500          |
| `Supplier`      | Suppliers                                                     | 7000         |
| `Product`       | Products, each linked to a supplier                           | 3000         |
| `[Order]`       | An order: customer, date, status                              | 5000         |
| `OrderDetail`   | The products in an order, with unit price and quantity        | 1            |
| `[Transaction]` | The payment for an order: total, method, date, status         | 9000         |

Placing an order creates a transaction, then the order, then one `OrderDetail` row per cart item, and keeps the transaction total up to date. Stock is not reduced when an order is placed.

### Security

- All queries take user input as parameters, not by building SQL strings.
- The app connects straight to SQL Server with Windows authentication, so the login screen decides which screens you see but isn't a real security boundary: anyone who can run the app on that machine can reach the database.
- The admin login is set in `Program.cs` (`adminEmail` and `adminPassword`, both `admin` by default). Change them before showing the app to anyone.
- Customer and staff passwords are stored in plain text, and the admin can see them in the Customers and Staff tables. Don't use real passwords.

<br>

## Running it locally

Requires **Windows**, **Visual Studio 2022** with the **.NET desktop development** workload (.NET 8), and **Microsoft SQL Server** (Express is fine) with **SQL Server Management Studio**.

1. Clone the repository and open `CircuitCentral.sln` in Visual Studio.
2. In SQL Server Management Studio, click **New Query**, paste the contents of `SQL QUERY.txt` and click **Execute**. This creates the `CircuitCentral` database with sample suppliers, customers, staff, products and orders. To start empty, run it only up to the end of the `OrderDetail` table.
3. In Visual Studio, connect to the database from **Server Explorer**. If the connection fails, set **Encrypt** to **Optional (False)**. This is fine for a local database.
4. Copy the connection string from the database's **Properties**.
5. Paste it into `ConnectionString` in the `Function` class in `Program.cs`, replacing the one there.
6. Optional: change `adminEmail` and `adminPassword` just below it.
7. Run the project (**F5**).

Log in as the admin, sign in with one of the sample customers from `SQL QUERY.txt`, or register a new customer.
