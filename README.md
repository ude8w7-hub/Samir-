# Samir-
NG SAMIR BOY 
<!DOCTYPE html>
<html>
<head>
  <title>FF Glory Panel</title>
  </head>
  <body>
    <h1>FF Glory Checker</h1>
      <input type="text" id="uid" placeholder="Enter UID">
        <button onclick="check()">Check</button>

          <p id="result"></p>

            <script>
                function check() {
                          let uid = document.getElementById("uid").value;
                                document.getElementById("result").innerText =
                                        "UID: " + uid + " | Glory: " + Math.floor(Math.random()*100000);
                }
                  </script>
                  </body>
                  </html>
                }