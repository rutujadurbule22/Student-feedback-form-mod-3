<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Student Feedback Form</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
<style>
    body {
        background: url(https://content3.jdmagicbox.com/comp/nagpur/o1/0712px712.x712.000906485948.p8o1/catalogue/s-b-jain-institute-of-tech-management-and-research-wardha-road-nagpur-management-institutes-8dwsv1rlnn.jpg) no-repeat center center/cover;
        height: 100vh;
        font-size: 14px;
    }
    .overlay {
        background: rgba(0,0,0,0.5);
        min-height: 100vh;
        padding: 30px 0;
    }
    /* LOGO */
    .logo {
        display: block;
        margin: 0 auto 10px;
        width: 80px; /* adjust size */
    }
    .card {
        max-width: 650px;
        margin: auto;
        border-radius: 15px;
        overflow: hidden;
        position: relative;

        background: url('https://content3.jdmagicbox.com/comp/nagpur/o1/0712px712.x712.000906485948.p8o1/catalogue/s-b-jain-institute-of-tech-management-and-research-wardha-road-nagpur-management-institutes-8dwsv1rlnn.jpg') no-repeat center center/cover;
    }
    .card::before {
        content: "";
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: rgba(0,0,0,0.6);
        z-index: 0;
    }
    .card-body {
        position: relative;
        z-index: 1;
        padding: 15px;
        color: white;
        text-align: center;
    }
    h3 {
        font-size: 20px;
        margin-bottom: 15px;
    }
    legend {
        font-size: 14px;
        font-weight: bold;
        color: white;
        text-align: left;
    }
    label {
        font-size: 13px;
        text-align: left;
        display: block;
    }
    .form-control,
    .form-select,
    textarea {
        font-size: 13px;
        padding: 6px;
        background: rgba(255,255,255,0.9);
    }
    .form-check-label {
        font-size: 13px;
        color: white;
        text-align: left;
    }
    .btn {
        font-size: 14px;
        padding: 8px;
    }
    fieldset {
        padding: 10px !important;
        margin-bottom: 12px !important;
        border: 1px solid rgba(255,255,255,0.5);
        border-radius: 8px;
        text-align: left;
    }
</style>
</head>
<body>
<div class="overlay">
<div class="container">
    <div class="card shadow-lg">
        <div class="card-body">
            <!-- 🔥 LOGO -->
            <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR7tiPpvrvPXxCx-i2oT04ONQN1rNwUzp-bjg&s" class="logo" alt="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR7tiPpvrvPXxCx-i2oT04ONQN1rNwUzp-bjg&s">
            <h3>Student Feedback Form</h3>
            <form>
                <!-- Student Details -->
                <fieldset>
                    <legend>Student Details</legend>
                    <div class="mb-2">
                        <label>Student Name</label>
                        <input type="text" class="form-control" required>
                    </div>
                    <div class="mb-2">
                        <label>USN Number</label>
                        <input type="text" class="form-control" required>
                    </div>
                    <div class="mb-2">
                        <label>Email</label>
                        <input type="email" class="form-control" required>
                    </div>
                    <div class="mb-2">
                        <label>Section</label>
                        <select class="form-select" required>
                            <option value="">Select Section</option>
                            <option>A</option>
                            <option>B</option>
                            <option>C</option>
                            <option>D</option>
                        </select>
                    </div>
                </fieldset>
                <!-- Course Details -->
                <fieldset>
                    <legend>Course Details</legend>
                    <div class="mb-2">
                        <label>Course Name</label>
                        <input type="text" class="form-control" required>
                    </div>
                    <label>Course Difficulty</label>
                    <div class="form-check">
                        <input class="form-check-input" type="radio" name="difficulty" required>
                        <label class="form-check-label">Easy</label>
                    </div>
                    <div class="form-check">
                        <input class="form-check-input" type="radio" name="difficulty">
                        <label class="form-check-label">Moderate</label>
                    </div>
                    <div class="form-check mb-2">
                        <input class="form-check-input" type="radio" name="difficulty">
                        <label class="form-check-label">Difficult</label>
                    </div>
                </fieldset>
                <!-- Feedback -->
                <fieldset>
                    <legend>Feedback</legend>
                    <!-- Feedback Section -->
<fieldset>
    <legend>Feedback</legend>
    <label>1. How do you rate the overall quality of the course?</label>
    <div class="radio-group">
        <input type="radio" name="q1" required> Excellent
        <input type="radio" name="q1"> Good
        <input type="radio" name="q1"> Average
        <input type="radio" name="q1"> Poor
    </div>
    <label>2. How well was the course content organized?</label>
    <div class="radio-group">
        <input type="radio" name="q2" required> Very Well
        <input type="radio" name="q2"> Well
        <input type="radio" name="q2"> Average
        <input type="radio" name="q2"> Poor
    </div>
    <label>3. How would you rate the teaching methods?</label>
    <div class="radio-group">
        <input type="radio" name="q3" required> Excellent
        <input type="radio" name="q3"> Good
        <input type="radio" name="q3"> Average
        <input type="radio" name="q3"> Poor
    </div>
    <label>4. How useful were the practical sessions/labs?</label>
    <div class="radio-group">
        <input type="radio" name="q4" required> Very Useful
        <input type="radio" name="q4"> Useful
        <input type="radio" name="q4"> Average
        <input type="radio" name="q4"> Not Useful
    </div>
    <label>5. Overall Rating (1 to 10)</label>
    <div class="range-container">
        <input type="range" min="1" max="10" required>
        <div class="range-labels">
            <span>1</span>
            <span>10</span>
        </div>
    </div>
    <label>6. Would you recommend this course?</label>
    <div class="radio-group">
        <input type="radio" name="recommend" required> Yes
        <input type="radio" name="recommend"> No
    </div>
    <label>7. Comments / Suggestions</label>
    <textarea rows="4" required></textarea>
</fieldset>
                    <div class="mb-2">
                        <label>Overall Rating (1 to 10)</label>
                        <input type="range" class="form-range" min="1" max="10" required>
                    </div>

                    <div class="mb-2">
                        <label>Comments / Suggestions</label>
                        <textarea class="form-control" rows="2" required></textarea>
                    </div>
                </fieldset>
                <div class="d-grid mt-2">
                    <button type="submit" class="btn btn-primary">
                        Submit Feedback
                    </button>
                </div>
            </form>
        </div>
    </div>
</div>
</div>
</body>
</html>
