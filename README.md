<!DOCTYPE html>
<html>
<head>
    <title>CGPA Calculator</title>
    <h1 align="center">Aravind vc Tech</h1>
    <style>
        body {
            font-family: 'Times New Roman', Times, serif, sans-serif;
            margin: 20px;
            background: #faf7f7;
        }
        h2 {
            text-align: center;
            color: #333;
        }
        .container {
            max-width: 500px;
            background: #fff;
            padding: 20px;
            margin: auto;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }
        input, select, button {
            padding: 8px;
            margin: 5px 0;
            width: 100%;
            border: 1px solid #ccc;
            border-radius: 5px;
        }
        button {
            background: #28a745;
            color: white;
            font-size: 16px;
            border: none;
            cursor: pointer;
        }
        button:hover {
            background: #218838;
        }
        .subject {
            margin-bottom: 15px;
            border-bottom: 1px dashed #ccc;
            padding-bottom: 10px;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>CGPA Calculator</h2>
    <label>Number of Subjects:</label>
    <input type="number" id="numSubjects" min="1" placeholder="Enter number of subjects">
    <button onclick="createSubjects()">Add Subjects</button>
    <form id="subjectsForm"></form>
    <button onclick="calculateCGPA()">Calculate CGPA</button>
    <h3 id="result"></h3>
</div>

<script>
function createSubjects() {
    const num = document.getElementById("numSubjects").value;
    const form = document.getElementById("subjectsForm");
    form.innerHTML = "";
    for (let i = 0; i < num; i++) {
        form.innerHTML += `
            <div class="subject">
                <label>Subject ${i+1} Credit:</label>
                <input type="number" min="1" placeholder="Credit" id="credit${i}">
                <label>Grade Point (0-10):</label>
                <input type="number" min="0" max="10" step="0.01" placeholder="Grade Point" id="grade${i}">
            </div>
        `;
    }
}

function calculateCGPA() {
    const num = document.getElementById("numSubjects").value;
    let totalCredits = 0;
    let totalPoints = 0;
    for (let i = 0; i < num; i++) {
        let credit = parseFloat(document.getElementById(`credit${i}`).value);
        let grade = parseFloat(document.getElementById(`grade${i}`).value);
        if (!isNaN(credit) && !isNaN(grade)) {
            totalCredits += credit;
            totalPoints += credit * grade;
        }
    }
    let cgpa = (totalPoints / totalCredits).toFixed(2);
    document.getElementById("result").innerHTML = "Your CGPA is: " + cgpa;
}
</script>

</body>
</html>
