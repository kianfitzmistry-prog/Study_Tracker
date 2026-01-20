<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StudyTrack - Your Personal Study Scheduler</title>
    <link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=Merriweather:wght@300;400;700;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="css/landing.css">
</head>
<body>
    <nav>
        <div class="nav-container">
            <div class="logo">📚 StudyTrack</div>
            <button class="nav-button" onclick="openSignupModal()">Get Started</button>
        </div>
    </nav>

    <section class="hero">
        <div class="hero-content">
            <h1>Your Study Schedule, Organized</h1>
            <p>Track your homeschool sessions, stay motivated, and build consistent study habits with a personalized tracker that adapts to your schedule.</p>
            <div class="hero-buttons">
                <button class="cta-button" onclick="openSignupModal()">Start Your Free Trial</button>
                <a href="#features" class="cta-button secondary">Learn More</a>
            </div>
        </div>
    </section>

    <section class="features" id="features">
        <h2 class="section-title">Everything You Need to Stay on Track</h2>
        <div class="features-grid">
            <div class="feature-card">
                <div class="feature-icon">✨</div>
                <h3>Fully Customizable</h3>
                <p>Create your own schedule with custom subjects, times, and days. Make it fit your unique learning style.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">📊</div>
                <h3>Progress Tracking</h3>
                <p>See your completion rates, track weekly hours, and visualize your consistency over time.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">💾</div>
                <h3>Auto-Save</h3>
                <p>Your progress saves automatically. Never lose track of what you've completed.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🎨</div>
                <h3>Beautiful Interface</h3>
                <p>Color-coded sessions, clean design, and an interface that makes studying feel less overwhelming.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">📱</div>
                <h3>Works Everywhere</h3>
                <p>Access your tracker on phone, tablet, or desktop. Study anywhere, track everywhere.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">🔔</div>
                <h3>Stay Motivated</h3>
                <p>Weekly summaries and progress stats help you stay consistent and build momentum.</p>
            </div>
        </div>
    </section>

    <section class="pricing">
        <h2 class="section-title">Simple, Affordable Pricing</h2>
        <div class="pricing-container">
            <div class="pricing-card">
                <h3>StudyTrack Pro</h3>
                <div class="price">$1</div>
                <div class="price-period">per month</div>
                <ul class="features-list">
                    <li>Unlimited custom schedules</li>
                    <li>Progress tracking & analytics</li>
                    <li>Auto-save functionality</li>
                    <li>Mobile & desktop access</li>
                    <li>Weekly summaries</li>
                    <li>Priority support</li>
                </ul>
                <button class="signup-button" onclick="openSignupModal()">Start Free 7-Day Trial</button>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 StudyTrack. Built for students who take their education seriously.</p>
    </footer>

    <!-- Signup Modal -->
    <div class="modal" id="signupModal">
        <div class="modal-content">
            <span class="close-modal" onclick="closeSignupModal()">&times;</span>
            <h2>Start Your Free Trial</h2>
            <p style="text-align: center; color: var(--text-light); margin-bottom: 20px;">
                7 days free, then $1/month. Cancel anytime.
            </p>
            
            <form id="signupForm" onsubmit="handleSignup(event)">
                <div class="form-group">
                    <label>Name</label>
                    <input type="text" id="name" required placeholder="Enter your name">
                </div>
                
                <div class="form-group">
                    <label>Email</label>
                    <input type="email" id="email" required placeholder="your@email.com">
                </div>
                
                <div class="form-group">
                    <label>Password</label>
                    <input type="password" id="password" required placeholder="Create a password" minlength="6">
                </div>

                <div class="payment-info">
                    <p><strong>Payment Integration</strong></p>
                    <p>This is a demo. In production, you'll integrate with:</p>
                    <p><strong>Stripe</strong> or <strong>PayPal</strong> for $1/month subscriptions</p>
                </div>

                <button type="submit" class="submit-button">Start Free Trial →</button>
            </form>
        </div>
    </div>

    <script src="js/landing.js"></script>
</body>
</html>
