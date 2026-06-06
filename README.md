# -Password-Generator-whit-HTML
A simple and responsive Password Generator built with HTML, CSS, and JavaScript.

# Password Generator

A simple and responsive Password Generator built with HTML, CSS, and JavaScript.

## Features

- Generate secure passwords
- Custom password length
- Include uppercase letters
- Include lowercase letters
- Include numbers
- Include symbols
- Copy password to clipboard

## Technologies

- HTML
- CSS
- JavaScript

## Usage

1. Open the application in your browser.
2. Select password length.
3. Choose character types.
4. Click "Generate Password".
5. Copy and use your password.

## License

MIT License


```<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Password Generator</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
height:100vh;
display:flex;
justify-content:center;
align-items:center;
background:#1e1e2f;
}

.container{
background:white;
padding:25px;
border-radius:15px;
width:350px;
box-shadow:0 5px 20px rgba(0,0,0,.3);
}

h2{
text-align:center;
margin-bottom:20px;
}

.password-box{
display:flex;
margin-bottom:15px;
}

.password-box input{
flex:1;
padding:10px;
font-size:16px;
}

.password-box button{
padding:10px;
cursor:pointer;
}

.options{
margin-bottom:15px;
}

.options label{
display:block;
margin:8px 0;
}

.generate{
width:100%;
padding:12px;
background:#4caf50;
color:white;
border:none;
border-radius:5px;
cursor:pointer;
font-size:16px;
}

.generate:hover{
background:#43a047;
}
</style>
</head>

<body>

<div class="container">
<h2>Password Generator</h2>

<div class="password-box">
<input type="text" id="password" readonly>
<button onclick="copyPassword()">Copy</button>
</div>

<label>Password Length: <span id="lengthValue">12</span></label>
<input type="range" id="length" min="4" max="32" value="12" style="width:100%; margin-bottom:15px;">

<div class="options">
<label><input type="checkbox" id="uppercase" checked> Uppercase</label>
<label><input type="checkbox" id="lowercase" checked> Lowercase</label>
<label><input type="checkbox" id="numbers" checked> Numbers</label>
<label><input type="checkbox" id="symbols" checked> Symbols</label>
</div>

<button class="generate" onclick="generatePassword()">Generate Password</button>
</div>

<script>
const lengthSlider = document.getElementById("length");
const lengthValue = document.getElementById("lengthValue");

lengthSlider.addEventListener("input", () => {
lengthValue.textContent = lengthSlider.value;
});

function generatePassword(){

const uppercase = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const lowercase = "abcdefghijklmnopqrstuvwxyz";
const numbers = "0123456789";
const symbols = "!@#$%^&*()_+[]{}<>?/";

let chars = "";

if(document.getElementById("uppercase").checked)
chars += uppercase;

if(document.getElementById("lowercase").checked)
chars += lowercase;

if(document.getElementById("numbers").checked)
chars += numbers;

if(document.getElementById("symbols").checked)
chars += symbols;

if(chars.length === 0){
alert("Select at least one option!");
return;
}

let password = "";
const length = parseInt(lengthSlider.value);

for(let i=0;i<length;i++){
password += chars.charAt(
Math.floor(Math.random()*chars.length)
);
}

document.getElementById("password").value = password;
}

function copyPassword(){
const password = document.getElementById("password");

if(password.value===""){
alert("Generate a password first!");
return;
}

navigator.clipboard.writeText(password.value);
alert("Password copied!");
}

generatePassword();
</script>

</body>
</html>```
