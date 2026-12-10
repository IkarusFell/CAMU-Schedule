# Ex08 CAMU Schedule using Bootstrap
## Date:02/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :

~~~

<!DOCTYPE html>
<html>
<head>
    <title>CAMU Schedule</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>

<div class="container mt-4">
    <h2 class="text-center text-primary">CAMU Schedule</h2>
    <h5 class="text-center">Class Timetable</h5>

    <table class="table table-bordered table-striped text-center mt-4">
       
            <tr>
                <th>Day</th>
                <th>9:00 - 10:00</th>
                <th>10:00 - 11:00</th>
                <th>11:00 - 12:00</th>
                <th>1:00 - 2:00</th>
            </tr>
        

        <tbody>
            <tr>
                <th>Monday</th>
                <td>-</td>
                <td>WebApplication</td>
                <td>-</td>
                <td>-I</td>
            </tr>

            <tr>
                <th>Tuesday</th>
                <td>-</td>
                <td>Engineering Design</td>
                <td>Software Enginneering</td>
                <td>Python</td>
            </tr>

            <tr>
                <th>Wednesday</th>
                <td>WebApplication</td>
                <td>-</td>
                <td>-</td>
                <td>BEEE</td>
            </tr>

            <tr>
                <th>Thursday</th>
                <td>WebApplication</td>
                <td>Python</td>
                <td>CareerDevSkills</td>
                <td>Engineering Design</td>
            </tr>

            <tr>
                <th>Friday</th>
                <td>CyberLaw</td>
                <td>-</td>
                <td>Software Engineering</td>
                <td>-</td>
            </tr>
        </tbody>
    
</div>

</body>
</html>

~~~
## OUTPUT:
<img width="778" height="582" alt="image" src="https://github.com/user-attachments/assets/6af66940-aca4-49b9-a630-3d3bb78363a5" />



## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
