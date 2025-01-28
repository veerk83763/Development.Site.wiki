<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Desktop View Page</title>
    <style>
        /* General Reset */
        body, html {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background: #f5f5f5;
            color: #333;
        }

        /* Main Container */
        .container {
            width: 1200px; /* Desktop width */
            margin: 0 auto; /* Center the page */
            background: #ffffff;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            padding: 20px;
        }

        /* Header */
        .header {
            text-align: center;
            padding: 20px 0;
            color: white;
            font-size: 2em;
            background: #0078d7;
            background: linear-gradient(to right,#ff7e5f, #feb47b, #6a11cb, #2575fc, #00d2ff); /* Gradient background */by
        }

        /* Main Content */
        .content {
            display: flex;
            justify-content: space-between;
            padding: 20px 0;
        }

        .content .left, .content .right {
            width: 48%; /* Two columns */
            background: #dfffd5;
            padding: 15px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
        }

        /* Footer */
        .footer {
            text-align: center;
            padding: 10px 0;
            background: linear-gradient(45deg, #ff6f61, #ffcc00, #33cc33, #3399ff, #aa66cc);
            color: white;
            margin-top: 20px;
        }
        
        .containertwo {
            width: 1220px;
            margin-top: 30px;
            background: #85ff40;
            text-align: right;
            padding: 10px;
        }

    </style>
</head>
<body>
    <!-- Main Container -->
    <div class="container">
        <!-- Header -->
        <div class="header">
            Desktop View Page
        </div>

        <!-- Content Section -->
        <div class="content">
            <!-- Left Content -->
            <div class="left">
                <h2>Left Section</h2>
                <p>This is the left content area, suitable for text, images, or navigation links.</p>
            </div>
            <!-- Right Content -->
            <div class="right">
                <h2>Right Section</h2>
                <p>This is the right content area, ideal for additional details or advertisements.</p>
            </div>
        </div>

        <!-- Footer -->
        <div class="footer">
            © 2025 Your Company. All rights reserved.
        </div>
    </div>
    
    <!-- Simple Container -->
    <div class="containertwo">
        <h1>Simple Container</h1>
        <p>This is a simple container with some content inside.</p>
    </div>
    
</body>
</html>
