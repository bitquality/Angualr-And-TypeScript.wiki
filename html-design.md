`             `


        `<!-- https://stackoverflow.com/questions/90178/make-a-div-fill-the-height-of-the-remaining-screen-space?rq=1 -->`

                `<html>`

                `<head>`
                    `<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">`
                    `<style>`
                        `body {`
                            `display: table;`

                        `}`

                        `ul#horizontal-list {`
                            `min-width: 696px;`
                            `list-style: none;`
                            `padding-top: 20px;`
                        `}`

                        `ul#horizontal-list li {`
                            `display: inline;`
                        `}`


                        `/* ul {`
                                        `list-style-type: none;`
                                        `margin: 0;`
                                        `padding: 0;`
                                        `width: 200px;`
                                        `background-color: #f1f1f1;`
                                        `border: 1px solid #555;`
                                    `}`

                                    `li a {`
                                        `display: block;`
                                        `color: #000;`
                                        `padding: 8px 16px;`
                                        `text-decoration: none;`
                                    `}`

                                    `li {`
                                        `text-align: center;`
                                        `border-bottom: 1px solid #555;`
                                    `}`

                                    `li:last-child {`
                                        `border-bottom: none;`
                                    `}`

                                    `li active {`
                                        `background-color: #4CAF50;`
                                        `color: white;`
                                    `}`

                                    `li hover:not(.active) {`
                                        `background-color: #555;`
                                        `color: white;`
                                    `} */`

                        `.newbtn {`
                            `background-color: #4CAF50;`
                            `border-color: #1fae52;`
                            `width: 80px;`
                            `height: 30px;`
                            `margin: 10px 10px;`
                            `color: #ffffff;`
                            `float: right;`
                            `font-family: gotham, helvetica, arial, sans-serif;`
                            `font-style: normal;`
                            `font-weight: 500;`
                        `}`

                        `.testlist-top {`
                            `float: right;`
                            `width: 100%;`
                            `height: 40px;`

                        `}`

                        `.testlist-bottom {`
                            `float: left;`
                            `width: 100%;`
                            `height: 100%;`

                        `}`

                        `.container {`
                            `display: flex;`
                            `/* expands automatically but wont work*/`
                            `/* overflow:auto;  */`
                        `}`



                        `.container-left-div {`
                            `background-color: green;`
                            `width: 25%;`
                            `float: left;`
                            `position: relative;`

                            `/* border-right: 2px solid black; */`
                        `}`

                        `.container-right-div {`
                            `background-color: lightblue;`
                            `width: 75%;`
                            `height: 500px;`
                            `float: right;`
                            `overflow-y: scroll;`
                        `}`

                        `.centered {`
                            `position: absolute;`
                            `top: 50%;`
                            `left: 50%;`
                            `transform: translate(-50%, -50%);`
                            `text-align: center;`
                        `}`

                        `.centered img {`
                            `width: 150px;`
                            `border-radius: 50%;`
                        `}`

                        `div.main-container {`
                            `width: 100%;`
                            `height: 100%;`
                            `border: 1px solid gray;`
                        `}`

                        `header,`
                        `footer {`
                            `padding: 1em;`
                            `color: white;`
                            `background-color: #203a35;`
                            `clear: right;`
                            `text-align: center;`
                        `}`

                        `nav {`
                            `float: left;`
                            `/* max-width: 160px; */`
                            `width: 30%;`
                            `margin: 0;`
                            `padding: 1em;`
                        `}`

                        `nav ul {`
                            `list-style-type: none;`
                            `padding: 0;`
                        `}`

                        `nav ul a {`
                            `text-decoration: none;`
                        `}`

                        `article {`
                            `margin-left: 170px;`
                            `border-left: 1px solid gray;`
                            `padding: 1em;`
                            `overflow: hidden;`
                            `bottom: 0px;`
                            `top: 0px;`
                        `}`
                    `</style>`
                `</head>`

                `<body>`


                    `<header>`
                        `<div class="header-content-top">`
                            `<!-- <h1>CaptureTest - An exploratory testing tool for Web and Selenium users.</h1> -->`
                            `<h1>test</h1>`

                        `</div>`
                    `</header>`

                    `<div>`
                        `<!-- http://jsfiddle.net/MsgrF/ -->`
                        `<div class="container">`

                            `<div class="container-left-div">`
                                `<div class="testlist-top">`
                                    `<button type="button" class="newbtn" title="Click to create a new test">+ New Test</button>`
                                `</div>`
                                `<div class="testlist-bottom">`
                                    `<ul role="menu" style="list-style-type: none;">`

                                        `<li>`
                                            `<input type="checkbox" class="toggle">`
                                            `<span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Launch app</span>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="remove">delete</a>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="edit">edit</a>`
                                        `</li>`
                                        `<li>`
                                            `<input type="checkbox" class="toggle">`
                                            `<span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Test Transfer</span>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="remove">delete</a>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="edit">edit</a>`
                                        `</li>`
                                        `<li>`
                                            `<input type="checkbox" class="toggle">`
                                            `<span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Test Preferences</span>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="remove">delete</a>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="edit">edit</a>`
                                        `</li>`
                                        `<li>`
                                            `<input type="checkbox" class="toggle">`
                                            `<span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Test Preferences</span>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="remove">delete</a>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="edit">edit</a>`
                                        `</li>`
                                        `<li>`
                                            `<input type="checkbox" class="toggle">`
                                            `<span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Test Preferences</span>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="remove">delete</a>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="edit">edit</a>`
                                        `</li>`
                                        `<li>`
                                            `<input type="checkbox" class="toggle">`
                                            `<span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Launch app</span>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="remove">delete</a>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="edit">edit</a>`
                                        `</li>`
                                        `<li>`
                                            `<input type="checkbox" class="toggle">`
                                            `<span id="task-1" contenteditable="false" spellcheck="false" class="task-title">Launch app</span>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="remove">delete</a>`
                                            `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/gopi%5B3%5D.html#"`
                                                `class="edit">edit</a>`
                                        `</li>`

                                    `</ul>`
                                `</div>`

                            `</div>`


                            `<div class="container-right-div">`
                                `<h1>London</h1>`
                                `<p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan`
                                    `area of over 13 million inhabitants.</p>`
                                `<p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back`
                                    `to its founding by the Romans, who named it Londinium.</p>`
                                `<p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan`
                                    `area of over 13 million inhabitants.</p>`
                                `<p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back`
                                    `to its founding by the Romans, who named it Londinium.</p>`
                                `<p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan`
                                    `area of over 13 million inhabitants.</p>`
                                `<p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back`
                                    `to its founding by the Romans, who named it Londinium.</p>`
                                `<p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan`
                                    `area of over 13 million inhabitants.</p>`
                                `<p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back`
                                    `to its founding by the Romans, who named it Londinium.</p>`
                                `<p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan`
                                    `area of over 13 million inhabitants.</p>`
                                `<p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back`
                                    `to its founding by the Romans, who named it Londinium.</p>`
                                
                                    `<p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan`
                                            `area of over 13 million inhabitants.</p>`
                                        `<p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back`
                                            `to its founding by the Romans, who named it Londinium.</p>`
                                        `<p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan`
                                            `area of over 13 million inhabitants.</p>`
                                        `<p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back`
                                            `to its founding by the Romans, who named it Londinium.</p>`
                                        `<p>London is the capital city of England. It is the most populous city in the United Kingdom, with a metropolitan`
                                            `area of over 13 million inhabitants.</p>`
                                        `<p>Standing on the River Thames, London has been a major settlement for two millennia, its history going back`
                                            `to its founding by the Romans, who named it Londinium.</p>`

                            `</div>`

                        `</div>`
                    `</div>`
                    `<footer>`
                        `<ul id="horizontal-list">`
                            `<li>`
                                `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/about.html">About</a>`
                            `</li>`
                            `<li>`
                                `<a href="file:///private/var/folders/22/525d5c651070vhq6w3q5grhw0000gp/T/com.microsoft.Outlook/Outlook%20Temp/contact.html">Contact</a>`
                            `</li>`
                            `<li>`
                                `<a href="mailto:bitquality@outlook.com">bitquality@outlook.com</a>`
                            `</li>`
                        `</ul>`
                        `<p>© Copyright © BitQuality Technologies Ltd.</p>`

                    `</footer>`




                `</body>`

                `</html>`