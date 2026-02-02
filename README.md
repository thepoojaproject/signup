<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Simple Login</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      min-height: 100vh;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }

    .login-container {
      background: white;
      padding: 40px 32px 24px;
      border-radius: 16px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.22);
      width: 100%;
      max-width: 420px;
      display: flex;
      flex-direction: column;
      min-height: 480px;
      position: relative;
    }

    h2 {
      text-align: center;
      margin-bottom: 32px;
      color: #333;
      font-size: 28px;
    }

    .form-group {
      margin-bottom: 24px;
      position: relative;
    }

    label {
      display: block;
      margin-bottom: 8px;
      color: #555;
      font-weight: 500;
    }

    input {
      width: 100%;
      padding: 14px 16px;
      border: 2px solid #ddd;
      border-radius: 8px;
      font-size: 16px;
      transition: all 0.2s;
    }

    input:focus {
      outline: none;
      border-color: #667eea;
      box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.2);
    }

    .password-wrapper {
      position: relative;
    }

    .toggle-password {
      position: absolute;
      right: 16px;
      top: 50%;
      transform: translateY(-8%);
      cursor: pointer;
      color: #777;
      font-size: 1.1rem;
      user-select: none;
    }

    button {
      width: 100%;
      padding: 14px;
      background: #667eea;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 17px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.25s;
      margin-top: 12px;
    }

    button:hover {
      background: #5a6fdc;
      transform: translateY(-2px);
    }

    .forgot {
      text-align: right;
      margin: 12px 0 20px;
    }

    .forgot a {
      color: #667eea;
      text-decoration: none;
      font-size: 0.95rem;
    }

    .forgot a:hover {
      text-decoration: underline;
    }

    .signup-text {
      text-align: center;
      margin-top: 24px;
      color: #666;
    }

    .signup-text a {
      color: #667eea;
      text-decoration: none;
      font-weight: 600;
    }

    .signup-text a:hover {
      text-decoration: underline;
    }

    /* Footer style */
    .footer-heart {
      margin-top: auto;              /* pushes to bottom */
      text-align: center;
      padding: 20px 0 12px;
      color: #777;
      font-size: 0.95rem;
    }

    .footer-heart span {
      color: #ff4d6d;
      font-size: 1.1rem;
    }
  </style>
</head>
<body>

  <div class="login-container">
    <h2>Sign In</h2>

    <form id="loginForm">
      <div class="form-group">
        <label for="email">Email</label>
        <input type="email" id="email" name="email" placeholder="name@example.com" required>
      </div>

      <div class="form-group">
        <label for="password">Password</label>
        <div class="password-wrapper">
          <input type="password" id="password" name="password" placeholder="••••••••" required>
          <span class="toggle-password" onclick="togglePassword()">👁️</span>
        </div>
      </div>

      <div class="forgot">
        <a href="#">Forgot password?</a>
      </div>

      <button type="submit">Login</button>
    </form>

    <div class="signup-text">
      Don't have an account? <a href="#">Sign up</a>
    </div>

    <!-- Cute footer added here -->
    <div class="footer-heart">
      Made in <span>💖</span> for Pooja
    </div>
  </div>

  <script>
    function togglePassword() {
      const passwordInput = document.getElementById('password');
      const toggleIcon = document.querySelector('.toggle-password');
      
      if (passwordInput.type === 'password') {
        passwordInput.type = 'text';
        toggleIcon.textContent = '🙈';
      } else {
        passwordInput.type = 'password';
        toggleIcon.textContent = '👁️';
      }
    }

    // Optional: prevent page reload for demo
    document.getElementById('loginForm').addEventListener('submit', (e) => {
      e.preventDefault();
      alert('Login attempt... (this is just a demo 💕)');
    });
  </script>

</body>
</html>
# signup
