# EX01 Developing a Simple Webserver

# Date:
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
```
<!DOCTYPE html>
<html>
<head>
    <title>My Laptop Configuration</title>

    <style>
        body {
            background-color: white;
            font-family: "Times New Roman", serif;
        }

        h1 {
            text-align: center;
            font-size: 36px;
            margin-top: 35px;
        }

        table {
            width: 55%;
            margin: 25px auto;
            border-collapse: collapse;
        }

        th, td {
            border: 2px solid black;
            padding: 4px;
            font-size: 18px;
        }

        th {
            text-align: center;
        }
    </style>
</head>

<body>

    <h1>My Laptop Configuration</h1>

    <table>
        <tr>
            <th>Component</th>
            <th>Specification</th>
        </tr>

        <tr>
            <td>CPU</td>
            <td>Intel(R) Core(TM) 5 210H (2.20 GHz)</td>
        </tr>

        <tr>
            <td>Installed RAM</td>
            <td>16.0 GB (15.7 GB usable)</td>
        </tr>

        <tr>
            <td>Storage</td>
            <td>110 GB of 477 GB used</td>
        </tr>

        <tr>
            <td>Graphics card</td>
            <td>Intel(R) Graphics (128 MB)</td>
        </tr>

        <tr>
            <td>System type</td>
            <td>64-bit operating system, x64-based processor</td>
        </tr>

        <tr>
            <td>Pen and touch support</td>
            <td>No pen or touch input is available for this display</td>
        </tr>

        <tr>
            <td>OS</td>
            <td>Windows 11 Home Single Language</td>
        </tr>
    </table>

</body>
</html>
```
# OUTPUT:
![alt text](<../Screenshot 2026-12-04 084806.png>)



# RESULT:
The program for implementing simple webserver is executed successfully.
