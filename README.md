

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BSBA - Financial Management</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, sans-serif;
            background-color: #f7f5ed;
            color: #333;
            line-height: 1.7;
        }

        /* Navigation */
        header {
            background-color: #174c38;
            padding: 18px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
        }

        .logo a {
            color: #e6c66b;
            font-size: 20px;
            font-weight: bold;
            text-decoration: none;
        }

        .logo a:hover {
            color: white;
        }

        nav a {
            color: #fff;
            text-decoration: none;
            margin-left: 18px;
            font-size: 14px;
        }

        nav a:hover {
            color: #e6c66b;
        }

        /* Home Section */
        .home {
            background-color: #1d5a42;
            color: white;
            padding: 90px 10%;
            text-align: center;
        }

        .home h1 {
            color: #e6c66b;
            font-size: 38px;
            margin-bottom: 15px;
        }

        .home p {
            max-width: 700px;
            margin: auto;
            font-size: 17px;
        }

        .home a {
            display: inline-block;
            margin-top: 25px;
            background-color: #a94442;
            color: white;
            padding: 11px 25px;
            text-decoration: none;
            border-radius: 5px;
        }

        .home a:hover {
            background-color: #873532;
        }

        /* General Sections */
        section {
            padding: 55px 10%;
        }

        section h2 {
            color: #174c38;
            font-size: 27px;
            margin-bottom: 18px;
            text-align: center;
        }

        section p {
            max-width: 850px;
            margin: 0 auto 15px;
            text-align: justify;
        }

        .gold-line {
            width: 65px;
            height: 4px;
            background-color: #d4ae4f;
            margin: 0 auto 28px;
            border-radius: 5px;
        }

        /* About Section */
        .about {
            background-color: #fffdf7;
        }

        /* Learning Areas */
        .learning {
            background-color: #f0eee3;
        }

        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .card {
            background-color: #fffdf7;
            padding: 23px;
            border-radius: 7px;
            border-top: 4px solid #d4ae4f;
            box-shadow: 0 2px 8px rgba(0,0,0,0.07);
        }

        .card h3 {
            color: #174c38;
            margin-bottom: 10px;
        }

        .card p {
            text-align: left;
            margin: 0;
            font-size: 14px;
        }

        /* Skills Section */
        .skills {
            background-color: #fffdf7;
        }

        .skills ul {
            max-width: 750px;
            margin: 20px auto;
            padding-left: 25px;
        }

        .skills li {
            margin-bottom: 10px;
        }

        /* Career Section */
        .careers {
            background-color: #f0eee3;
        }

        .career-list {
            max-width: 750px;
            margin: 20px auto;
        }

        .career-list li {
            margin-bottom: 12px;
            padding: 10px;
            background-color: #fffdf7;
            border-left: 4px solid #a94442;
            list-style-position: inside;
        }

        /* Why Choose Section */
        .why {
            background-color: #fffdf7;
        }

        .quote {
            max-width: 800px;
            margin: 25px auto 0;
            padding: 25px;
            background-color: #174c38;
            color: white;
            text-align: center;
            border-radius: 7px;
        }

        .quote strong {
            color: #e6c66b;
        }

        /* Footer */
        footer {
            background-color: #174c38;
            color: white;
            text-align: center;
            padding: 25px 10%;
            font-size: 13px;
        }

        footer span {
            color: #e6c66b;
        }

        /* Clickable Name */
        .my-name {
            color: #e6c66b;
            font-size: 18px;
            font-weight: bold;
            text-decoration: none;
        }

        .my-name:hover {
            color: white;
            text-decoration: underline;
        }

        .name-indicator {
            color: #f0eee3;
            font-size: 11px;
            margin-top: 2px;
            margin-bottom: 10px;
            font-style: italic;
        }

        /* Mobile View */
        @media (max-width: 600px) {
            header {
                flex-direction: column;
                gap: 12px;
            }

            nav {
                text-align: center;
            }

            nav a {
                display: inline-block;
                margin: 5px 7px;
                font-size: 13px;
            }

            .home {
                padding: 65px 7%;
            }

            .home h1 {
                font-size: 29px;
            }

            section {
                padding: 40px 7%;
            }
        }
    </style>
</head>

<body>

    <!-- Navigation -->
    <header>
        <div class="logo">
            <a href="https://navotaspolytechniccollege.edu.ph/"
               target="_blank">
                Navotas Polytechnic College
            </a>
        </div>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#learning">What We Learn</a>
            <a href="#skills">Skills</a>
            <a href="#careers">Careers</a>
        </nav>
    </header>

    <!-- Home -->
    <div class="home" id="home">
        <h1>BSBA - Financial Management</h1>

        <p>
            Understanding money, managing resources, and making
            smart financial decisions. Discover what the Bachelor
            of Science in Business Administration major in
            Financial Management is all about.
        </p>

        <a href="#about">Explore the Course</a>
    </div>

    <!-- About -->
    <section class="about" id="about">
        <h2>What is BSBA - FM?</h2>
        <div class="gold-line"></div>

        <p>
            Bachelor of Science in Business Administration major
            in Financial Management (BSBA-FM) is a college program
            that focuses on managing the financial resources of
            businesses and organizations.
        </p>

        <p>
            This course teaches students how money is handled,
            planned, invested, and used effectively. It provides
            knowledge about financial planning, banking,
            investments, business finance, and financial decision-making.
        </p>

        <p>
            Through this program, students learn how organizations
            maintain financial stability, manage risks, and make
            decisions that support business growth.
        </p>
    </section>

    <!-- Learning Areas -->
    <section class="learning" id="learning">
        <h2>What Will You Learn?</h2>
        <div class="gold-line"></div>

        <p>
            BSBA-FM introduces students to different areas of
            finance and business. Some of the important topics
            covered in this program include:
        </p>

        <div class="cards">

            <div class="card">
                <h3>Financial Management</h3>
                <p>
                    Learn how businesses plan, organize, and
                    control their financial resources.
                </p>
            </div>

            <div class="card">
                <h3>Investment Management</h3>
                <p>
                    Understand investments, financial markets,
                    and how people and businesses grow their money.
                </p>
            </div>

            <div class="card">
                <h3>Banking and Finance</h3>
                <p>
                    Learn about banking operations, financial
                    institutions, and financial services.
                </p>
            </div>

            <div class="card">
                <h3>Financial Planning</h3>
                <p>
                    Understand how to prepare budgets, set
                    financial goals, and plan future expenses.
                </p>
            </div>

            <div class="card">
                <h3>Risk Management</h3>
                <p>
                    Learn how to identify financial risks and
                    make decisions to reduce possible losses.
                </p>
            </div>

            <div class="card">
                <h3>Business Finance</h3>
                <p>
                    Study how businesses raise, use, and manage
                    money to support their operations.
                </p>
            </div>

        </div>
    </section>

    <!-- Skills -->
    <section class="skills" id="skills">
        <h2>Skills You Can Develop</h2>
        <div class="gold-line"></div>

        <p>
            Aside from learning financial concepts, BSBA-FM
            students also develop useful skills that can help
            them in their future careers.
        </p>

        <ul>
            <li><strong>Analytical Thinking</strong> – Understanding financial information and evaluating situations.</li>

            <li><strong>Decision-Making</strong> – Choosing appropriate actions based on financial information.</li>

            <li><strong>Problem-Solving</strong> – Finding solutions to financial and business challenges.</li>

            <li><strong>Communication</strong> – Explaining financial ideas and working with other people.</li>

            <li><strong>Financial Literacy</strong> – Understanding how money, savings, investments, and expenses work.</li>

            <li><strong>Planning and Organization</strong> – Managing tasks, resources, and financial goals effectively.</li>
        </ul>
    </section>

    <!-- Careers -->
    <section class="careers" id="careers">
        <h2>Possible Career Opportunities</h2>
        <div class="gold-line"></div>

        <p>
            Graduates of BSBA-FM may pursue different career
            opportunities in banks, corporations, financial
            institutions, government offices, and other
            organizations.
        </p>

        <ul class="career-list">
            <li>Financial Analyst</li>
            <li>Bank Officer or Bank Staff</li>
            <li>Credit Analyst</li>
            <li>Financial Planner</li>
            <li>Investment Assistant</li>
            <li>Budget Analyst</li>
            <li>Financial Management Associate</li>
            <li>Business or Finance Officer</li>
        </ul>

        <p>
            The career path will depend on a graduate's skills,
            experience, qualifications, and professional development.
        </p>
    </section>

    <!-- Why Choose -->
    <section class="why">
        <h2>Why Choose BSBA - FM?</h2>
        <div class="gold-line"></div>

        <p>
            Financial management plays an important role in
            every business. Organizations need people who
            understand how to handle money, manage resources,
            and make responsible financial decisions.
        </p>

        <p>
            BSBA-FM is a good choice for students who are
            interested in business, finance, banking,
            investments, and understanding how money works.
            It can also help students develop financial
            knowledge that they can apply in their personal
            lives and future careers.
        </p>

        <div class="quote">
            <strong>Manage Money. Make Decisions. Build the Future.</strong>
            <p style="text-align:center; margin-top:10px;">
                Financial knowledge is an important step toward
                a better understanding of business and success.
            </p>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>
            <a href="https://drive.google.com/file/d/1cWZA5-eKeLpdl7LaPtnJHLwJhGLj4s8V/view?usp=drive_link" target="_blank" class="my-name">
                PORRAS, RAVEN AMADEUS T.
            </a>
        </p>

        <p class="name-indicator">
           
        </p>


        <p>Course Showcase Website</p>

    </footer>

</body>
</html>
