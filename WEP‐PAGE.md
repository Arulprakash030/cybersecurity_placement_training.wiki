TO CREATING A FORM WEBSITE

HTML CODE:


<!DOCTYPE html>
<html>
        <head>
          </head>
          <body>
            <link rel="stylesheet" href="new.css">
            <div class="wrapper">
              <form action="#">
                <h2>ARUL-WEBSITE</h2>
                  <div class="input-field">
                  <input type="Name" id="Name" name="username" placeholder="Enter your name" required>
                  <label>Enter your Name</label>
                </div>
                <div class="input-field">
                <input type="email" id="email" name="email" placeholder="Enter your email" required>
                <label>Enter your email</label>
                </div>
                <div class="input-field">
                    <input type="password" id="password" name="password" placeholder="Enter your password" required>
                  <label>Enter your password</label>
                  
                </div>
                <div class="input-field">
                    <input type="Department" id="Department" name="Department" placeholder="Enter your Department" required>
                  <label>Enter your Department</label>
                   </div>
                   <div class="input-field">
                    <input type="date" name="date" id="date" required>
                   </div>
                  </label>
                  <input type="file" name="File Upload" accept=".png, .jpg, .jpeg" required>
                  <br>
                <button type="submit">Log In</button>
                <div class="register">
                </div>
            </form>
            <b><a href="https://arul.vercel.app/">arul-website
            </a></b>
            <div>
            <b><a href="https://bio.site/Arulprakash">arul-bio-site</a></div></b>
            </div>
        </body>
</html>
css code:

@import url("https://fonts.googleapis.com/css2?family=Open+Sans:wght@200;300;400;500;600;700&display=swap");

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Open Sans", sans-serif;
}

body {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  width: 100%;
  padding: 0 10px;
}

body::before {
  content: "";
  position: absolute;
  width: 100%;
  height: 100%;
  background: url("https://www.codingnepalweb.com/demos/create-glassmorphism-login-form-html-css/hero-bg.jpg"), #000;
  background-position:center;
  background-size: cover;
}

.wrapper {
  width: 400px;
  border-radius: 8px;
  padding: 30px;
  text-align: center;
  border: 1px solid rgba(255, 255, 255, 0.5);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
}

form {
  display: flex;
  flex-direction: column;
}

h2 {
  font-size: 2rem;
  margin-bottom: 20px;
  color: #fff;
}

.input-field {
  position: relative;
  border-bottom: 2px solid #ccc;
  margin: 15px 0;
}

.input-field label {
  position: absolute;
  top: 50%;
  left: 0;
  transform: translateY(-50%);
  color: #fff;
  font-size: 16px;
  pointer-events: none;
  transition: 0.15s ease;
}

.input-field input {
  width: 100%;
  height: 40px;
  background: transparent;
  border: none;
  outline: none;
  font-size: 16px;
  color: #fff;
}

.input-field input:focus~label,
.input-field input:valid~label {
  font-size: 0.8rem;
  top: 10px;
  transform: translateY(-120%);
}

.forget {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin: 25px 0 35px 0;
  color: #fff;
}

#remember {
  accent-color: #fff;
}

.forget label {
  display: flex;
  align-items: center;
}

.forget label p {
  margin-left: 8px;
}

.wrapper a {
  color: #efefef;
  text-decoration: none;
}

.wrapper a:hover {
  text-decoration: underline;
}

button {
  background: #fff;
  color: #000;
  font-weight: 600;
  border: none;
  padding: 12px 20px;
  cursor: pointer;
  border-radius: 3px;
  font-size: 16px;
  border: 2px solid transparent;
  transition: 0.3s ease;
}

button:hover {
  color: #fff;
  border-color: #fff;
  background: rgba(255, 255, 255, 0.15);
}


output:

![354180691-3b8b51ca-bf49-4784-a440-09d22bc49f95](https://github.com/user-attachments/assets/6e753c07-60a8-41c9-a40a-bef641056321)




