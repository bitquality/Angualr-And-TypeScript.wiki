<!DOCTYPE html>
<html>

<head>
    <style>
        ul#horizontal-list {
            min-width: 696px;
            list-style: none;
            padding-top: 20px;
        }

        ul#horizontal-list li {
            display: inline;
        }


        /* ul {
            list-style-type: none;
            margin: 0;
            padding: 0;
            width: 200px;
            background-color: #f1f1f1;
            border: 1px solid #555;
        }

        li a {
            display: block;
            color: #000;
            padding: 8px 16px;
            text-decoration: none;
        }

        li {
            text-align: center;
            border-bottom: 1px solid #555;
        }

        li:last-child {
            border-bottom: none;
        }

        li active {
            background-color: #4CAF50;
            color: white;
        }

        li hover:not(.active) {
            background-color: #555;
            color: white;
        } */

        newbtn {
            height: 42px;
            border: 1px solid #58a3c7;
            background-color: #58a3c7;
            font: italic 18px/40px Arial, sans-serif;
            color: black;
            margin: 0;
            padding: 0;
            cursor: pointer;
        }

        .content-left-div {
            float: left;
            width: 20%;
            background-color: linen;
            height: 100%;
        }

        .content-right-div {
            background-color: lime;
            width: 80%;
            height: 100%;
            float: right;
        }

        .centered {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
        }

        .centered img {
            width: 150px;
            border-radius: 50%;
        }

        div.main-container {
            width: 100%;
            height: 100%;
            border: 1px solid gray;
        }

        header,
        footer {
            padding: 1em;
            color: white;
            background-color: green;
            clear: right;
            text-align: center;
        }

        nav {
            float: left;
            /* max-width: 160px; */
            width: 30%;
            margin: 0;
            padding: 1em;
        }

        nav ul {
            list-style-type: none;
            padding: 0;
        }

        nav ul a {
            text-decoration: none;
        }

        article {
            margin-left: 170px;
            border-left: 1px solid gray;
            padding: 1em;
            overflow: hidden;
            bottom: 0px;
            top: 0px;
        }
    </style>
</head>

<body>


    <header>
        <div class="header-content-top">
            <h1>CaptureTest - An exploratory testing tool for Web and Selenium users.</h1>
        </div>
    </header>
    <div>
        <div>

            <div class="content-left-div">
                <div>
                    <button type="button">+ New Test</button>
                </div>
                <div>
                    <ul role="menu" style="list-style-type: none;">

                        <li>
                            <input type="checkbox" class="toggle">
                            <span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Launch app</span>
                            <a href="#" class="remove">delete</a>
                            <a href="#" class="edit">edit</a>
                        </li>
                        <li>
                            <input type="checkbox" class="toggle">
                            <span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Test Transfer</span>
                            <a href="#" class="remove">delete</a>
                            <a href="#" class="edit">edit</a>
                        </li>
                        <li>
                            <input type="checkbox" class="toggle">
                            <span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Test Preferences</span>
                            <a href="#" class="remove">delete</a>
                            <a href="#" class="edit">edit</a>
                        </li>
                    </ul>
                </div>
            </div>


            <div class="content-right-div">
                <h1>London</h1>
                <p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan
                    area of over 13 million inhabitants.</p>
                <p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back
                    to its founding by the Romans, who named it Londinium.</p>
                <p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan
                    area of over 13 million inhabitants.</p>
                <p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back
                    to its founding by the Romans, who named it Londinium.</p>

            </div>

        </div>

        <footer>
            <ul id="horizontal-list">
                <li>
                    <a href="about.html">About</a>
                </li>
                <li>
                    <a href="contact.html">Contact</a>
                </li>
                <li>
                    <a href="mailto:bitquality@outlook.com">bitquality@outlook.com</a>
                </li>
            </ul>
            <p>© Copyright &copy; BitQuality Technologies Ltd.</p>

        </footer>

    </div>
</body>

</html>