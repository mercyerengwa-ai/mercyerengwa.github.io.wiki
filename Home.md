<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>investment- Future Banking</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Courier New', monospace;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
            color: #ffffff;
            overflow-x: hidden;
            min-height: 100vh;
        }

        /* Animated background grid */
        .grid-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            /* background-image:
                linear-gradient(rgba(0, 255, 255, 0.1) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 255, 255, 0.1) 1px, transparent 1px); */
            background-size: 50px 50px;
            animation: gridMove 20s linear infinite;
            z-index: -1;
        }

        @keyframes gridMove {
            0% {
                transform: translate(0, 0);
            }

            100% {
                transform: translate(50px, 50px);
            }
        }

        /* Header */
        header {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(10, 10, 26, 0.9);
            backdrop-filter: blur(10px);
            border-bottom: 2px solid #00ffff;
            z-index: 1000;
            padding: 1rem 2rem;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #00ffff;
            text-shadow: 0 0 20px #00ffff;
            animation: logoGlow 2s ease-in-out infinite alternate;
        }

        @keyframes logoGlow {
            from {
                text-shadow: 0 0 20px #00ffff, 0 0 30px #00ffff;
            }

            to {
                text-shadow: 0 0 30px #00ffff, 0 0 40px #00ffff, 0 0 50px #00ffff;
            }
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: #ffffff;
            text-decoration: none;
            padding: 0.5rem 1rem;
            border: 1px solid transparent;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .nav-links a:hover {
            color: #00ffff;
            border-color: #00ffff;
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.5);
        }

        /* Main container */
        .container {
            margin-top: 80px;
            padding: 2rem;
            max-width: 1200px;
            margin-left: auto;
            margin-right: auto;
        }

        /* Hero section */
        .hero {
            text-align: center;
            padding: 4rem 0;
            position: relative;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            background: linear-gradient(45deg, #00ffff, #0080ff, #00ffff);
            background-clip: text;
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            animation: textShine 3s ease-in-out infinite;
        }

        @keyframes textShine {

            0%,
            100% {
                background-position: 0% 50%;
            }

            50% {
                background-position: 100% 50%;
            }
        }

        .hero p {
            font-size: 1.2rem;
            opacity: 0.8;
            margin-bottom: 2rem;
        }

        /* Account cards */
        .accounts-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin: 3rem 0;
        }

        .account-card {
            background: linear-gradient(135deg, rgba(0, 255, 255, 0.1) 0%, rgba(0, 128, 255, 0.1) 100%);
            border: 1px solid rgba(0, 255, 255, 0.3);
            border-radius: 15px;
            padding: 2rem;
            position: relative;
            overflow: hidden;
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .account-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 255, 255, 0.2);
            border-color: #00ffff;
        }

        .account-card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, rgba(0, 255, 255, 0.1), transparent);
            transform: rotate(45deg);
            transition: all 0.5s ease;
            opacity: 0;
        }

        .account-card:hover::before {
            animation: cardShine 1s ease-in-out;
        }

        @keyframes cardShine {
            0% {
                transform: translateX(-100%) translateY(-100%) rotate(45deg);
                opacity: 0;
            }

            50% {
                opacity: 1;
            }

            100% {
                transform: translateX(100%) translateY(100%) rotate(45deg);
                opacity: 0;
            }
        }

        .account-type {
            color: #00ffff;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            margin-bottom: 1rem;
        }

        .account-balance {
            font-size: 2.5rem;
            font-weight: bold;
            margin-bottom: 1rem;
            color: #ffffff;
        }

        .account-number {
            color: rgba(255, 255, 255, 0.6);
            font-family: 'Courier New', monospace;
            letter-spacing: 2px;
        }

        /* Quick actions */
        .quick-actions {
            margin: 4rem 0;
        }

        .section-title {
            font-size: 2rem;
            margin-bottom: 2rem;
            color: #00ffff;
            text-align: center;
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 2px;
            background: linear-gradient(90deg, transparent, #00ffff, transparent);
        }

        .actions-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
        }

        .action-btn {
            background: rgba(0, 0, 0, 0.5);
            border: 2px solid #00ffff;
            color: #ffffff;
            padding: 2rem 1rem;
            border-radius: 10px;
            font-size: 1.1rem;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            text-align: center;
        }

        .action-btn:hover {
            background: rgba(0, 255, 255, 0.1);
            transform: scale(1.05);
            box-shadow: 0 0 30px rgba(0, 255, 255, 0.3);
        }

        .action-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 255, 255, 0.2), transparent);
            transition: left 0.5s ease;
        }

        .action-btn:hover::before {
            left: 100%;
        }

        /* Transaction history */
        .transactions {
            margin: 4rem 0;
        }

        .transaction-list {
            background: rgba(0, 0, 0, 0.3);
            border: 1px solid rgba(0, 255, 255, 0.3);
            border-radius: 15px;
            padding: 2rem;
        }

        .transaction-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
            border-bottom: 1px solid rgba(0, 255, 255, 0.1);
            transition: all 0.3s ease;
            opacity: 0;
            transform: translateX(-50px);
            animation: slideInLeft 0.5s ease forwards;
        }

        .transaction-item:nth-child(1) {
            animation-delay: 0.1s;
        }

        .transaction-item:nth-child(2) {
            animation-delay: 0.2s;
        }

        .transaction-item:nth-child(3) {
            animation-delay: 0.3s;
        }

        .transaction-item:nth-child(4) {
            animation-delay: 0.4s;
        }

        @keyframes slideInLeft {
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .transaction-item:hover {
            background: rgba(0, 255, 255, 0.05);
            padding-left: 1rem;
            border-radius: 5px;
        }

        .transaction-info h4 {
            color: #ffffff;
            margin-bottom: 0.3rem;
        }

        .transaction-date {
            color: rgba(255, 255, 255, 0.6);
            font-size: 0.9rem;
        }

        .transaction-amount {
            font-size: 1.2rem;
            font-weight: bold;
        }

        .positive {
            color: #00ff88;
        }

        .negative {
            color: #ff4444;
        }

        /* Floating particles */
        .particle {
            position: absolute;
            width: 2px;
            height: 2px;
            background: #00ffff;
            border-radius: 50%;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes float {

            0%,
            100% {
                transform: translateY(0) translateX(0) scale(0);
                opacity: 0;
            }

            10% {
                opacity: 1;
            }

            50% {
                transform: translateY(-100px) translateX(50px) scale(1);
                opacity: 1;
            }

            90% {
                opacity: 1;
            }
        }

        /* Mobile responsiveness */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero h1 {
                font-size: 2rem;
            }

            .accounts-grid,
            .actions-grid {
                grid-template-columns: 1fr;
            }

            .container {
                padding: 1rem;
            }
        }

        /* Cyberpunk loading animation */
        .loading-bar {
            width: 100%;
            height: 4px;
            background: rgba(0, 255, 255, 0.2);
            position: relative;
            overflow: hidden;
            margin: 2rem 0;
        }

        .loading-fill {
            height: 100%;
            background: linear-gradient(90deg, #00ffff, #0080ff, #00ffff);
            width: 0%;
            animation: loadingFill 3s ease-in-out infinite;
        }

        @keyframes loadingFill {
            0% {
                width: 0%;
            }

            50% {
                width: 100%;
            }

            100% {
                width: 0%;
            }
        }
    </style>
</head>

<body>
    <div class="grid-bg"></div>

    <header>
        <nav>
            <div class="logo">FABIO-BANKS</div>
            <ul class="nav-links">
                 <!-- <li><a href="Home.html">Home</a></li> -->
                <li><a href="accounts.html">Accounts</a></li>
                <li><a href="transfers.html">Transfers</a></li>
                <li><a href="investments.html">Investments</a></li>
                <li><a href="support.html">Support</a></li>
            </ul>
        </nav>
    </header>

    <div class="container">
        <section class="hero">
            <h1>Welcome to the World of Banking</h1>
            <p>Experience next-generation financial services with quantum-secured transactions</p>
            <div class="loading-bar">
                <div class="loading-fill"></div>
            </div>
        </section>

      <section class="accounts-grid" id="accounts">
            <div class="account-card" data-account="checking">
                <div class="account-type">Quantum Checking</div>
                <div class="account-balance">$24,891.50</div>
                <div class="account-number">**** **** **** 4521</div>
            </div>

            <div class="account-card" data-account="savings">
                <div class="account-type">Neural Savings</div>
                <div class="account-balance">$156,723.89</div>
                <div class="account-number">**** **** **** 7892</div>
            </div>

            <div class="account-card" data-account="investment">
                <div class="account-type">Cryptomania</div>
                <div class="account-balance">$89,456.12</div>
                <div class="account-number">**** **** **** 3366</div>
            </div>
        </section>

        <section class="quick-actions">
            <h2 class="section-title">Quick Actions</h2>
            <div class="actions-grid">
                <button class="action-btn" data-action="transfer">
                    <div>⚡ Transactions</div>
                </button>
                <button class="action-btn" data-action="pay">
                    <div>💎 Payment Of Bills</div>
                </button>
                <button class="action-btn" data-action="deposit">
                    <div>🚀 Deposition</div>
                </button>
                <button class="action-btn" data-action="invest">
                    <div>🌟 investment</div>
                </button>
            </div>
        </section>

        <section class="transactions">
            <h2 class="section-title">Recent Transactions</h2>
            <div class="transaction-list"> 
                <div cl`ass="transaction-item">
                    <div class="transaction-info">
                        <h4>Quantum Coffee Co.</h4>
                        <div class="transaction-date">Today, 2:33 PM</div>
                    </div>
                    <div class="transaction-amount negative">-$150.99</div>
                </div>

                <div class="transaction-item">
                    <div class="transaction-info">
                        <h4>Salary Deposit</h4>
                        <div class="transaction-date">Yesterday, 9:00 AM</div>
                    </div>
                    <div class="transaction-amount positive">+$50,500.00</div>
                </div>

                <div class="transaction-item">
                    <div class="transaction-info">
                        <h4>Neural Supermarket</h4>
                        <div class="transaction-date">Sep 2, 2026</div>
                    </div>
                    <div class="transaction-amount negative">-$127.45</div>
                </div>

                <div class="transaction-item">
                    <div class="transaction-info">
                        <h4>Crypto Dividend</h4>
                        <div class="transaction-date">Sep 1, 2026</div>
                    </div>
                    <div class="transaction-amount positive">+$299.99</div>
                </div>
            </div>
        </section>
    </div>


    <script>
        // Particle system
        function createParticle() {
            const particle = document.createElement('div');
            particle.className = 'particle';
            particle.style.left = Math.random() * window.innerWidth + 'px';
            particle.style.top = window.innerHeight + 'px';
            particle.style.animationDelay = Math.random() * 3 + 's';
            document.body.appendChild(particle);

            setTimeout(() => {
                if (particle.parentNode) {
                    particle.parentNode.removeChild(particle);
                }
            }, 6000);
        }

        // Create particles periodically
        setInterval(createParticle, 300);

        // Account card interactions
        const accountCards = document.querySelectorAll('.account-card');
        accountCards.forEach(card => {
            card.addEventListener('mouseenter', function () {
                this.style.background = 'linear-gradient(135deg, rgba(0, 255, 255, 0.2) 0%, rgba(0, 128, 255, 0.2) 100%)';
            });

            card.addEventListener('mouseleave', function () {
                this.style.background = 'linear-gradient(135deg, rgba(0, 255, 255, 0.1) 0%, rgba(0, 128, 255, 0.1) 100%)';
            });

            card.addEventListener('click', function () {
                const accountType = this.querySelector('.account-type').textContent;
                showNotification(`Accessing ${accountType}...`);

                // Simulate loading effect
                this.style.transform = 'scale(0.95)';
                setTimeout(() => {
                    this.style.transform = 'scale(1)';
                }, 150);
            });
        });

        // Action button interactions
        const actionBtns = document.querySelectorAll('.action-btn');
        actionBtns.forEach(btn => {
            btn.addEventListener('click', function () {
                const action = this.getAttribute('data-action');
                showNotification(`Initializing ${action}...`);

                // Add ripple effect
                createRipple(this, event);
            });
        });

        // Ripple effect
        function createRipple(element, event) {
            const rect = element.getBoundingClientRect();
            const size = Math.max(rect.width, rect.height);
            const x = event.clientX - rect.left - size / 2;
            const y = event.clientY - rect.top - size / 2;

            const ripple = document.createElement('div');
            ripple.style.cssText = `
                position: absolute;
                width: ${size}px;
                height: ${size}px;
                left: ${x}px;
                top: ${y}px;
                background: rgba(0, 255, 255, 0.3);
                border-radius: 50%;
                transform: scale(0);
                animation: rippleEffect 0.6s ease-out;
                pointer-events: none;
            `;

            element.style.position = 'relative';
            element.appendChild(ripple);

            setTimeout(() => {
                if (ripple.parentNode) {
                    ripple.parentNode.removeChild(ripple);
                }
            }, 600);
        }

        // Add ripple animation to CSS
        const style = document.createElement('style');
        style.textContent = `
            @keyframes rippleEffect {
                to {
                    transform: scale(2);
                    opacity: 0;
                }
            }
        `;
        document.head.appendChild(style);

        // Notification system
        function showNotification(message) {
            const notification = document.createElement('div');
            notification.style.cssText = `
                position: fixed;
                top: 100px;
                right: 20px;
                background: linear-gradient(135deg, rgba(0, 255, 255, 0.9), rgba(0, 128, 255, 0.9));
                color: #000;
                padding: 1rem 2rem;
                border-radius: 10px;
                font-weight: bold;
                z-index: 10000;
                transform: translateX(100%);
                transition: transform 0.3s ease;
                box-shadow: 0 10px 30px rgba(0, 255, 255, 0.3);
            `;
            notification.textContent = message;

            document.body.appendChild(notification);

            setTimeout(() => {
                notification.style.transform = 'translateX(0)';
            }, 100);

            setTimeout(() => {
                notification.style.transform = 'translateX(100%)';
                setTimeout(() => {
                    if (notification.parentNode) {
                        notification.parentNode.removeChild(notification);
                    }
                }, 300);
            }, 3000);
        }

        // Smooth scrolling for navigation
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Transaction item hover effects
        const transactionItems = document.querySelectorAll('.transaction-item');
        transactionItems.forEach(item => {
            item.addEventListener('mouseenter', function () {
                this.style.transform = 'translateX(10px)';
                this.style.borderLeft = '4px solid #00ffff';
            });

            item.addEventListener('mouseleave', function () {
                this.style.transform = 'translateX(0)';
                this.style.borderLeft = 'none';
            });
        });

        // Dynamic balance updates (simulation)
        function updateBalances() {
            const balances = document.querySelectorAll('.account-balance');
            balances.forEach(balance => {
                const currentValue = parseFloat(balance.textContent.replace(/[$,]/g, ''));
                const change = (Math.random() - 0.5) * 100;
                const newValue = currentValue + change;

                // Animate the change
                balance.style.color = change > 0 ? '#00ff88' : '#ff4444';
                setTimeout(() => {
                    balance.style.color = '#ffffff';
                }, 1000);

                balance.textContent = '$' + newValue.toLocaleString('en-US', {
                    minimumFractionDigits: 2,
                    maximumFractionDigits: 2
                });
            });
        }

        // Update balances every 10 seconds
        setInterval(updateBalances, 10000);

        // Initialize with welcome notification
        setTimeout(() => {
            showNotification('Welcome to Apex Bank! All systems online.');
        }, 1000);
    </script>
</body>

</html>
