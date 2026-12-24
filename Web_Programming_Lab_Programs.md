# Web Programming Lab Programs

JavaScript and PHP lab programs (BCA). Source: the *Web Programming* textbook lab appendix (Skyward Publishers).

**How to run**
- `.html` files: open directly in a browser.
- `.php` files: place in the WAMP `www` folder (usually `C:\wamp64\www`), start WAMP, and open `http://localhost/<filename>.php`.

## Contents
1. Form validation
2. Math expression evaluator
3. Layers and animation
4. Sum of N natural numbers
5. Current date in words
6. Student result and grade
7. Employee payroll
8. Background colour by day
9. Prime numbers and Fibonacci series
10. Remove duplicates from a sorted list
11. Star pattern
12. Search data by criteria
13. Captcha code
14. Store and read image from database
15. File read and write
16. Student database (add, update, delete)
17. Input validation
18. Cookies
19. College webpage
20. Exception handling

---

## Program 1: Form validation
Create a form with textboxes, radio buttons and checkboxes. Validate the email format and 10-digit mobile number, and alert on empty fields.

`FormValidation.html`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Form Validation</title>
    <script>
        function validateForm() {
            var email = document.forms["myForm"]["email"].value;
            var mobile = document.forms["myForm"]["mobile"].value;
            var name = document.forms["myForm"]["name"].value;
            var emailRegex = /^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,4}$/;
            var mobileRegex = /^[0-9]{10}$/;

            if (name == "") {
                alert("Name must be filled out");
                return false;
            }
            if (!emailRegex.test(email)) {
                alert("Invalid email format");
                return false;
            }
            if (!mobileRegex.test(mobile)) {
                alert("Mobile number must be 10 digits");
                return false;
            }
        }
    </script>
</head>
<body>
    <form name="myForm" onsubmit="return validateForm()" method="post">
        Name: <input type="text" name="name"><br><br>
        Email: <input type="text" name="email"><br><br>
        Mobile: <input type="text" name="mobile"><br><br>
        Gender:
        <input type="radio" name="gender" value="male"> Male
        <input type="radio" name="gender" value="female"> Female<br><br>
        Hobbies:
        <input type="checkbox" name="hobby1" value="Reading"> Reading
        <input type="checkbox" name="hobby2" value="Traveling"> Traveling<br><br>
        <input type="submit" value="Submit">
    </form>
</body>
</html>
```

## Program 2: Math expression evaluator
Accept a mathematical expression, evaluate it and display the result.

`MathExprEvaluation.html`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Math Expression Evaluator</title>
</head>
<body>
    <form id="mathForm">
        <label for="expression">Enter Mathematical Expression:</label>
        <input type="text" id="expression" name="expression">
        <input type="button" value="Evaluate" onclick="evaluateExpression()">
    </form>
    <div id="result"></div>

    <script>
        function evaluateExpression() {
            try {
                var expression = document.getElementById('expression').value;
                var result = eval(expression);
                document.getElementById('result').innerText = 'Result: ' + result;
            } catch (error) {
                document.getElementById('result').innerText = 'Invalid expression';
            }
        }
    </script>
</body>
</html>
```

## Program 3: Layers and animation
Create a page with dynamic effects, including layers and basic animation.

`DynamicPage.html`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Dynamic Page with Animation</title>
    <style>
        .layer {
            width: 200px;
            height: 200px;
            background-color: skyblue;
            position: absolute;
            text-align: center;
            line-height: 200px;
            border-radius: 10px;
            left: 0;
            top: 100px;
        }
    </style>
</head>
<body>
    <div id="movingLayer" class="layer">Web Programming</div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const layer = document.getElementById('movingLayer');
            let position = 0;
            let direction = 1;

            setInterval(() => {
                if (position > window.innerWidth - 200 || position < 0) {
                    direction *= -1;
                }
                position += 5 * direction;
                layer.style.left = position + 'px';
            }, 50);
        });
    </script>
</body>
</html>
```

## Program 4: Sum of N natural numbers
Use a user-defined function.

`SumofNnumbers.html`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Sum of Natural Numbers</title>
    <script>
        function sumOfNaturalNumbers(n) {
            let sum = 0;
            for (let i = 1; i <= n; i++) {
                sum += i;
            }
            return sum;
        }

        function calculateSum() {
            let n = document.getElementById("numberInput").value;
            n = parseInt(n);
            if (!isNaN(n) && n > 0) {
                let sum = sumOfNaturalNumbers(n);
                alert("Sum of first " + n + " natural numbers is: " + sum);
            } else {
                alert("Please enter a positive integer.");
            }
        }
    </script>
</head>
<body>
    <h2>Sum of N Natural Numbers</h2>
    <label for="numberInput">Enter a number:</label>
    <input type="number" id="numberInput" min="1">
    <button onclick="calculateSum()">Calculate Sum</button>
</body>
</html>
```

## Program 5: Current date in words
Use arrays to show the day, month and year.

`CurrentDate.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Current Date in Words</title>
</head>
<body>
    <h1>Today's Date</h1>
    <p id="dateInWords"></p>

    <script>
        // Arrays containing the names of days and months
        const days = ["Sunday", "Monday", "Tuesday", "Wednesday", "Thursday", "Friday",
                      "Saturday"];
        const months = ["January", "February", "March", "April", "May", "June", "July",
                        "August", "September", "October", "November", "December"];

        // Getting the current date
        const now = new Date();

        // Extracting the day, month, and year from the current date
        const dayName = days[now.getDay()];
        const monthName = months[now.getMonth()];
        const year = now.getFullYear();
        const date = now.getDate();

        // Constructing the date string
        const dateString = `${dayName}, ${monthName} ${date}, ${year}`;

        // Displaying the date string in the webpage
        document.getElementById("dateInWords").innerText = dateString;
    </script>
</body>
</html>
```

## Program 6: Student result and grade
Find total, average, result and grade.

`StudentInformation.html`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Student Information</title>
    <script>
        function calculateResults() {
            var marks = document.getElementsByClassName('marks');
            var total = 0;
            for(var i = 0; i < marks.length; i++) {
                total += parseInt(marks[i].value, 10);
            }
            var average = total / marks.length;
            var result = average >= 40 ? 'Pass' : 'Fail';
            var grade = '';
            if (average >= 80) {
                grade = 'A';
            } else if (average >= 60) {
                grade = 'B';
            } else if (average >= 40) {
                grade = 'C';
            } else {
                grade = 'F';
            }
            document.getElementById('total').innerHTML = 'Total: ' + total;
            document.getElementById('average').innerHTML = 'Average: ' + average.toFixed(2);
            document.getElementById('result').innerHTML = 'Result: ' + result;
            document.getElementById('grade').innerHTML = 'Grade: ' + grade;
        }
    </script>
</head>
<body>
    <h2>Student Information</h2>
    <form>
        Name: <input type="text" id="name"><br><br>
        Marks 1: <input type="number" class="marks"><br><br>
        Marks 2: <input type="number" class="marks"><br><br>
        Marks 3: <input type="number" class="marks"><br><br>
        <button type="button" onclick="calculateResults()">Calculate</button>
    </form>
    <p id="total"></p>
    <p id="average"></p>
    <p id="result"></p>
    <p id="grade"></p>
</body>
</html>
```

## Program 7: Employee payroll
Find DA, HRA, PF, tax, gross pay, deductions and net pay.

`EmployeePayroll.html`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Employee Payroll Calculation</title>
</head>
<body>

<h1>Employee Information Form</h1>

<form id="employeeForm">
    <label for="basicPay">Basic Pay: </label>
    <input type="number" id="basicPay" name="basicPay"><br><br>
    <input type="button" value="Calculate" onclick="calculatePay()">
</form>

<h2>Payroll Details</h2>
<p id="result"></p>
<script>
    function calculatePay() {
        const basicPay = parseFloat(document.getElementById('basicPay').value);

        // Constants for percentages (can be adjusted as per rules)
        const DA_PERCENT = 20; // 20% of Basic Pay
        const HRA_PERCENT = 15; // 15% of Basic Pay
        const PF_PERCENT = 12; // 12% of Basic Pay
        const TAX_PERCENT = 10; // 10% of Gross Pay

        // Calculations
        const DA = basicPay * (DA_PERCENT / 100);
        const HRA = basicPay * (HRA_PERCENT / 100);
        const PF = basicPay * (PF_PERCENT / 100);
        const GrossPay = basicPay + DA + HRA;
        const Tax = GrossPay * (TAX_PERCENT / 100);
        const Deductions = PF + Tax;
        const NetPay = GrossPay - Deductions;

        // Displaying the results
        const resultDiv = document.getElementById('result');
        resultDiv.innerHTML = `
            <strong>Basic Pay:</strong> ${basicPay.toFixed(2)}<br>
            <strong>DA:</strong> ${DA.toFixed(2)}<br>
            <strong>HRA:</strong> ${HRA.toFixed(2)}<br>
            <strong>Gross Pay:</strong> ${GrossPay.toFixed(2)}<br>
            <strong>PF:</strong> ${PF.toFixed(2)}<br>
            <strong>TAX:</strong> ${Tax.toFixed(2)}<br>
            <strong>Total Deductions:</strong> ${Deductions.toFixed(2)}<br>
            <strong>Net Pay:</strong> ${NetPay.toFixed(2)}
        `;
    }
</script>

</body>
</html>
```

## Program 8: Background colour by day
Change the background colour based on the day of the week, using arrays.

`ColorChange.php`
```php
<!DOCTYPE html>
<html>
<head>
    <title>Color Change by Day</title>
    <?php
        $daysOfWeek = array(
            'Sunday' => '#FF5733',
            'Monday' => '#33FF57',
            'Tuesday' => '#3357FF',
            'Wednesday' => '#FFFF33',
            'Thursday' => '#FF33FF',
            'Friday' => '#33FFFF',
            'Saturday' => '#FF3333'
        );

        $currentDay = date('l'); // Gets the full textual representation of the day
        $backgroundColor = '#FFFFFF'; // Default color

        if (array_key_exists($currentDay, $daysOfWeek)) {
            $backgroundColor = $daysOfWeek[$currentDay];
        }
    ?>
    <style>
        body {
            background-color: <?php echo $backgroundColor; ?>;
        }
    </style>
</head>
<body>
    <h1>Welcome! Today is <?php echo $currentDay; ?>.</h1>
</body>
</html>
```

## Program 9: Prime numbers and Fibonacci series

`PrimeFibo.php`
```php
<?php

function generatePrimes($maxNumber) {
    echo "Prime numbers up to $maxNumber: ";
    for ($number = 2; $number <= $maxNumber; $number++) {
        $isPrime = true;
        for ($i = 2; $i <= sqrt($number); $i++) {
            if ($number % $i == 0) {
                $isPrime = false;
                break;
            }
        }
        if ($isPrime) {
            echo $number . " ";
        }
    }
    echo "<br>";
}

function fibonacciSeries($numTerms) {
    $first = 0;
    $second = 1;

    echo "Fibonacci Series ($numTerms terms): ";
    for ($i = 0; $i < $numTerms; $i++) {
        echo $first . " ";
        $next = $first + $second;
        $first = $second;
        $second = $next;
    }
    echo "<br>";
}

// Call the functions with desired parameters
generatePrimes(50); // Generate prime numbers up to 50
fibonacciSeries(10); // Generate 10 terms of the Fibonacci series

?>
```

## Program 10: Remove duplicates from a sorted list

`DuplicateRemoval.php`
```php
<?php
function removeDuplicates($array) {
    $result = array_values(array_unique($array));
    return $result;
}

$sortedList = [1, 1, 2, 2, 3, 3, 4, 5, 5];  // Example sorted list
$uniqueList = removeDuplicates($sortedList);

echo "Original List: ";
print_r($sortedList);
echo "<br> Unique List: ";
print_r($uniqueList);
?>
```

## Program 11: Star pattern
```
*****
****
***
**
*
```

`Pattern.php`
```php
<?php
// Total number of rows for the pattern
$rows = 5;

for ($i = $rows; $i > 0; $i--) {
    // Printing leading spaces
    for ($j = $rows - $i; $j > 0; $j--) {
        echo "&nbsp;"; // Non-breaking space for HTML output
    }

    // Printing asterisks
    for ($k = 0; $k < $i; $k++) {
        echo "*";
    }

    // Move to the next line
    echo "<br>";
}
?>
```

## Program 12: Search data by different criteria

`SearchCriteria.php`
```php
<?php

// Sample data array
$data = [
    ['id' => 1, 'name' => 'Srikanth', 'age' => 30],
    ['id' => 2, 'name' => 'Srinath', 'age' => 35],
    ['id' => 3, 'name' => 'Srinivas', 'age' => 50],
    ['id' => 4, 'name' => 'Smayan', 'age' => 45],
    ['id' => 4, 'name' => 'Saatvik', 'age' => 50]
];

// Function to search by criteria
function searchByCriteria($data, $criteria) {
    $results = [];

    foreach ($data as $entry) {
        $match = true;
        foreach ($criteria as $key => $value) {
            if (!isset($entry[$key]) || $entry[$key] != $value) {
                $match = false;
                break;
            }
        }
        if ($match) {
            $results[] = $entry;
        }
    }

    return $results;
}

// Search criteria
$criteria = ['age' => 50];

// Execute search
$searchResults = searchByCriteria($data, $criteria);

// Display results
echo "Search Results:<br>";
print_r($searchResults);

?>
```

## Program 13: Captcha code

`Captcha.php`
```php
<?php
session_start();

function generateCaptchaCode($length = 6) {
    $characters = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ';
    $charactersLength = strlen($characters);
    $randomString = '';
    for ($i = 0; $i < $length; $i++) {
        $randomString .= $characters[rand(0, $charactersLength - 1)];
    }
    return $randomString;
}
echo "Captcha Code is : ".generateCaptchaCode();
?>
```

## Program 14: Store and read image from database

Database setup (run in phpMyAdmin):
```sql
CREATE DATABASE IF NOT EXISTS myDB;
USE myDB;
CREATE TABLE images (
    id INT AUTO_INCREMENT PRIMARY KEY,
    image_name VARCHAR(255),
    image_type VARCHAR(50),
    image_data MEDIUMBLOB
);
```

`ImageUpload.php`
```php
<?php
$conn = new mysqli("localhost", "root", "", "myDB"); // Update with your credentials
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

if (isset($_GET['id'])) {
    // Display Image
    $id = intval($_GET['id']);
    $stmt = $conn->prepare("SELECT image_type, image_data FROM images WHERE id = ?");
    $stmt->bind_param("i", $id);
    $stmt->execute();
    $stmt->bind_result($imageType, $imageData);
    $stmt->fetch();
    header("Content-Type: " . $imageType);
    echo $imageData;
    exit;
}

if ($_SERVER["REQUEST_METHOD"] == "POST" && isset($_FILES["image"])) {
    // Upload Image
    $imageData = file_get_contents($_FILES["image"]["tmp_name"]);
    $imageName = $_FILES["image"]["name"];
    $imageType = $_FILES["image"]["type"];

    $stmt = $conn->prepare("INSERT INTO images(image_name,image_type,image_data) VALUES (?,?, ?)");
    $stmt->bind_param("sss", $imageName, $imageType, $imageData);
    $stmt->execute();
}

function displayImages($conn) {
    // Display Uploaded Images
    $sql = "SELECT id, image_name FROM images";
    $result = $conn->query($sql);
    while ($row = $result->fetch_assoc()) {
        echo "<img src='?id=" . $row["id"] . "' alt='" . $row["image_name"] . "'><br>";
    }
}
?>

<!DOCTYPE html>
<html>
<head>
    <title>Image Upload and Display</title>
</head>
<body>
    <h1>Upload and Display Images</h1>
    <form method="post" enctype="multipart/form-data">
        Select image to upload:
        <input type="file" name="image" id="image">
        <input type="submit" value="Upload Image" name="submit">
    </form>

    <h2>Uploaded Images:</h2>
    <?php displayImages($conn); ?>

    <?php $conn->close(); ?>
</body>
</html>
```

## Program 15: File read and write using form controls

`FileReadWrite.php`
```php
<!DOCTYPE html>
<html>
<head>
    <title>File Reader and Writer</title>
</head>
<body>
    <form action="FileReadWrite.php" method="post">
        <label for="textdata">Enter Text:</label><br>
        <textarea name="textdata" id="textdata"></textarea>
        <input type="submit" value="Write to File"><br><br>
    </form>

    <form action="FileReadWrite.php" method="post" enctype="multipart/form-data">
        <label for="filedata">Upload File to Read File Contents:</label><br>
        <input type="file" name="filedata" id="filedata">
        <input type="submit" value="Read File Contents"><br><br>
    </form>
</body>
</html>
<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    if (!empty($_POST['textdata'])) {
        file_put_contents("output.txt", $_POST['textdata']);
        echo "Data written to file.<br>";
    }

    if (!empty($_FILES['filedata']['tmp_name'])) {
        $fileContent = file_get_contents($_FILES['filedata']['tmp_name']);
        echo "File content: " . htmlspecialchars($fileContent) . "<br>";
    }
}
?>
```

## Program 16: Student database (add, update, delete)

Database setup:
```sql
CREATE DATABASE IF NOT EXISTS myDB;
USE myDB;
CREATE TABLE student (
    regno INT PRIMARY KEY,
    name VARCHAR(50),
    age INT,
    course VARCHAR(50)
);
```

`StudentDatabase.php`
```php
<?php
$conn = new mysqli("localhost", "root", "", "myDB"); // Establish connection
if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error); // Connection error
}

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $regno = $_POST['regno'];
    $name = $_POST['name'];
    $age = $_POST['age'];
    $course = $_POST['course'];

    switch ($_POST['action']) {
        case 'Add':
            $sql = "INSERT INTO student VALUES ('$regno','$name','$age', '$course')";
            break;
        case 'Update':
            $sql = "UPDATE student SET name='$name',age='$age',course='$course' WHERE regno='$regno'";
            break;
        case 'Delete':
            $sql = "DELETE FROM student WHERE regno='$regno'";
            break;
    }
    if ($conn->query($sql) === FALSE) {
        echo "Error: " . $sql . "<br>" . $conn->error;
    }
}

// Function to display students
function displayStudents($conn) {
    $sql = "SELECT * FROM student";
    $result = $conn->query($sql);

    if ($result->num_rows > 0) {
        echo "<table border='1'><tr><th>Reg No</th><th>Name</th><th>Age</th><th>Course</th></tr>";
        while ($row = $result->fetch_assoc()) {
            echo "<tr><td>" . $row["regno"] .
                "</td><td>" . $row["name"] .
                "</td><td>" . $row["age"] .
                "</td><td>" . $row["course"] .
                "</td></tr>";
        }
        echo "</table>";
    } else {
        echo "0 results";
    }
}

?>
<!DOCTYPE html>
<html>
<head>
    <title>Student Database Management</title>
</head>
<body>
    <h1>Manage Students</h1>
    <form method="post">
        Reg No: <input type="text" name="regno" required><br><br>
        Name: <input type="text" name="name"><br><br>
        Age: <input type="number" name="age"><br><br>
        Course: <input type="text" name="course"><br><br>
        <input type="submit" name="action" value="Add">
        <input type="submit" name="action" value="Update">
        <input type="submit" name="action" value="Delete">
    </form>

    <?php
        displayStudents($conn); // Display students
        $conn->close(); // Close connection
    ?>
</body>
</html>
```

## Program 17: Input validation

`InputValidation.php`
```php
<!DOCTYPE html>
<html>
<head>
    <title>Input Validation</title>
</head>
<body>
    <form method="post">
        Name: <input type="text" name="name"><br><br>
        Email: <input type="text" name="email"><br><br>
        <input type="submit" name="submit" value="Submit">
    </form>
</body>
</html>

<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $name = $_POST['name'];
    $email = $_POST['email'];

    if (empty($name)) {
        echo "Name is required.<br><br>";
    } else {
        echo "Name: " . $name . "<br><br>";
    }

    if (empty($email)) {
        echo "Email is required.<br><br>";
    } elseif (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
        echo "Invalid email format.<br><br>";
    } else {
        echo "Email: " . $email . "<br><br>";
    }
}
?>
```

## Program 18: Setting and retrieving a cookie

`cookie.php`
```php
<!DOCTYPE html>
<html>
<head>
    <title>Cookie Handler</title>
</head>
<body>
    <?php
    // Check if the form has been submitted
    if ($_SERVER["REQUEST_METHOD"] == "POST") {
        // Set the cookie with a name and value from the form (expires in 30 days)
        setcookie("username", $_POST['username'], time() + (86400 * 30), "/");
        echo "<p>Cookie set. Reload the page to see the cookie value.</p>";
    }

    // Check if the cookie named "username" exists
    if(isset($_COOKIE["username"])) {
        echo "<p>Welcome back, " . htmlspecialchars($_COOKIE["username"]) . "!</p>";
    } else {
        echo "<p>Welcome, guest!</p>";
    }
    ?>

    <!-- HTML form to set a cookie -->
    <form method="post" action="<?php echo htmlspecialchars($_SERVER["PHP_SELF"]);?>">
        <label for="username">Enter your name:</label><br>
        <input type="text" id="username" name="username"><br>
        <input type="submit" value="Set Cookie">
    </form>
</body>
</html>
```

## Program 19: College webpage
Four files in the same folder, plus a `logo.jpg` image.

`index.php`
```php
<!DOCTYPE html>
<html>
<head>
    <title>Skyward Institute of Computer Applications</title>
    <style>
        body {
            font-family: Arial, sans-serif;
        }
        header {
            background-color: #f8f9fa;
            padding: 20px;
            text-align: center;
        }
        nav {
            margin: 20px 0;
            text-align: center;
        }
        nav a {
            margin: 0 15px;
        }
    </style>
</head>
<body>
    <header>
        <img src="logo.jpg" alt="Skyward Institute of Computer Applications Logo" width="100">
        <h1>Skyward Institute of Computer Applications</h1>
        <p>157, 3RD MAIN, CHAMRAJPET BANGALORE 560018</p>
    </header>
    <nav>
        <a href="index.php">Home</a>
        <a href="about.php">About Us</a>
        <a href="courses.php">Courses</a>
        <a href="contact.php">Contact Us</a>
    </nav>
    <main>
        <h2>Welcome to Skyward Institute of Computer Applications</h2>
        <p>We provide best training on computer application courses.</p>
    </main>
</body>
</html>
```

`about.php`
```php
<!DOCTYPE html>
<html>
<head>
    <title>About Us - Skyward Institute of Computer Applications</title>
</head>
<body>
    <h1>About Us</h1>
    <p>Skyward Institute of Computer Applications was founded in 2010 with the aim to provide quality education in the field of computer applications...</p>
</body>
</html>
```

`courses.php`
```php
<!DOCTYPE html>
<html>
<head>
    <title>Courses - Skyward Institute of Computer Applications</title>
</head>
<body>
    <h1>Courses</h1>
    <h2>BCA</h2>
    <h2>MCA</h2>
</body>
</html>
```

`contact.php`
```php
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us - Skyward Institute of Computer Applications</title>
</head>
<body>
    <h1>Contact Us</h1>
    <p>Address: 157, 3RD MAIN, CHAMRAJPET BANGALORE 560018</p>
    <p>Phone: +91-9611185999</p>
    <p>Email: skyward.publishers@gmail.com</p>
</body>
</html>
```

## Program 20: Exception handling
Divide by zero and date format checking.

`ExceptionHandling.php`
```php
<?php

// Exception handling for division by zero
function divide($numerator, $denominator) {
    if ($denominator == 0) {
        throw new Exception("Cannot divide by zero.");
    }
    return $numerator / $denominator;
}

// Exception handling for checking date format
function checkDateFormat($date, $format = 'Y-m-d') {
    $dateTime = DateTime::createFromFormat($format, $date);
    if (!$dateTime || $dateTime->format($format) != $date) {
        throw new Exception("Invalid date format.");
    }
    echo "The date " . $date . " is valid.<br>";
    return true;
}

// Testing Division
try {
    echo divide(10, 2) . "<br>"; // Should work
    echo divide(10, 0) . "<br>"; // Should throw exception
} catch (Exception $e) {
    echo "Division error: " . $e->getMessage() . "<br>";
}

// Testing Date Format
try {
    checkDateFormat("2023-03-10"); // Should work and confirm validity
    checkDateFormat("10/03/2023"); // Should throw exception
} catch (Exception $e) {
    echo "Date error: " . $e->getMessage() . "<br>";
}

?>
```
