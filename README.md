# 🔐 GAuth - Professional Minecraft Authentication Plugin

██████╗ █████╗ ██╗ ██╗████████╗██╗ ██╗
██╔════╝ ██╔══██╗██║ ██║╚══██╔══╝██║ ██║
██║ ███╗███████║██║ ██║ ██║ ███████║
██║ ██║██╔══██║██║ ██║ ██║ ██╔══██║
╚██████╔╝██║ ██║╚██████╔╝ ██║ ██║ ██║
╚═════╝ ╚═╝ ╚═╝ ╚═════╝ ╚═╝ ╚═╝ ╚═╝



**Version:** 2.0.0  
**Author:** GokuXZI (@GokuXZI)  
**Platform:** PaperMC 1.20+  
**Java:** 17+

---
# 📞 Contact
**Telegram**: @GokuXZI
**discord**: goku.mm

╔══════════════════════════════════════════════════════════════╗
║                                                              ║
║   GAuth v2.0.0 - Professional Minecraft Authentication      ║
║                                                              ║
║              Made with ❤️ by GokuXZI                         ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
Thank you for using GAuth!

 *** 🎮 Happy Gaming! 🎮***


## 📋 Description

GAuth is a comprehensive, production-ready authentication plugin designed for cracked (offline-mode) Minecraft servers. It provides robust security features while supporting both Java Edition and Bedrock Edition players through Geyser + Floodgate integration.

**Why GAuth?**
- Complete security for offline-mode servers
- Every player must authenticate - including admins and operators
- Session persistence - no need to login every time
- Bedrock Edition support via Floodgate
- Email-based password recovery
- Discord security notifications
- Anti-brute force protection
- Anti-impersonation system

---

## ✨ Features

### 🔒 Core Authentication
- Player registration with password confirmation
- Secure login system with session support
- Session persistence across server restarts (3 hours default)
- Automatic session restoration on reconnect
- Manual logout command

### 🛡️ Security Features
- **BCrypt Password Hashing** - Industry-standard security
- **Anti-Impersonation** - Prevents session hijacking
- **Rate Limiting** - Protects against brute-force attacks
- **IP Limits** - Maximum 3 accounts per IP address
- **Account Lockout** - After 5 failed login attempts
- **Command Blocking** - No commands before authentication
- **Movement Blocking** - Players frozen until authenticated
- **Tab-Complete Blocking** - Hide commands from unauthenticated players

### 🔐 Pre-Login Restrictions
Until authenticated, players CANNOT:
- Move or jump
- Drop or pickup items
- Break or place blocks
- Open inventories
- Send chat messages
- Execute any commands (except auth commands)
- Interact with entities
- Take or deal damage

### 📧 Password Recovery
- Set recovery email with `/setemail`
- Request password reset via `/resetpassword`
- 6-digit OTP sent to email
- OTP valid for 10 minutes
- Secure password reset with `/verifyotp`

### 📱 Multi-Platform Support
- **Java Edition** - Full support
- **Bedrock Edition** - Via Geyser + Floodgate
- Extended timeout for Bedrock players (touch controls)
- XUID tracking for Bedrock players

### 🔔 Discord Integration
- Webhook notifications for:
  - Successful logins
  - New registrations
  - Failed login attempts
  - Password resets
  - Security alerts (brute force, impersonation)

### 👨‍💼 Administration
- Force login players
- Force register players
- Unregister/delete accounts
- Set player passwords
- View player auth info
- View active sessions
- Purge inactive accounts
- Database backup system
- Detailed statistics

### 💾 Database Support
- **SQLite** - Default, zero configuration
- **MySQL** - For large servers and networks
- HikariCP connection pooling
- Automatic table creation
- Database backup and restore

---

## 📋 Requirements

### Required
| Component | Version |
|-----------|---------|
| Java | 17 or higher |
| Server | PaperMC 1.20+ (or Purpur) |
| RAM | 512MB+ recommended |

### Optional Dependencies
| Plugin | Purpose |
|--------|---------|
| Geyser-Spigot | Bedrock player connection |
| Floodgate-Spigot | Bedrock player authentication |

---

## 📦 Installation

### Step 1: Download/Build Plugin
Place `GAuth-2.0.0.jar` in your server's `plugins/` folder.

### Step 2: Configure Server
For cracked/offline server support, edit `server.properties`:
```properties
online-mode=false
```

Step 3: First Start
1. Start your server
2. GAuth will create default configuration files
3. Stop the server

Step 4: Configure Plugin

Edit plugins/GAuth/config.yml as needed (see Configuration section)

Step 5: Final Start
Start your server - GAuth is now active!
Created Files:

plugins/GAuth/
├── config.yml       # Main configuration
├── messages.yml     # Translatable messages
├── users.db         # SQLite database (auto-created)
├── logs/            # Audit logs
│   └── audit_YYYY-MM-DD.log
├── backups/         # Database backups
└── lang/            # Language files (future)


⚙️ Configuration
Main Settings (config.yml)
Database Configuration

database:
  # Type: "sqlite" or "mysql"
  type: "sqlite"
  
  # SQLite settings
  sqlite:
    filename: "users.db"
  
  # MySQL settings (if type is "mysql")
  mysql:
    host: "localhost"
    port: 3306
    database: "gauth"
    username: "root"
    password: "password"
    useSSL: false
    tablePrefix: "gauth_"
    
    
   # Authentication Settings
   
   authentication:
  login:
    # Seconds to authenticate before kick
    timeout: 60
    
    # Max failed attempts before lockout
    maxAttempts: 5
    
    # Lockout duration in minutes
    lockoutDuration: 15
    
    # Command cooldown in seconds
    commandCooldown: 3
    
  registration:
    # Max accounts per IP (0 = unlimited)
    maxAccountsPerIP: 3
    
    # Require email during registration
    requireEmail: false
    
    
 # Password Requirements
 authentication:
  password:
    minLength: 6
    maxLength: 32
    requireUppercase: false
    requireLowercase: false
    requireNumber: false
    requireSpecialChar: false
    preventUsernameInPassword: true
    
    # Blocked passwords
    blacklist:
      - "123456"
      - "password"
      - "minecraft"
      
  # Session Settings
  session:
  # Session duration in milliseconds (3 hours = 10800000)
  duration: 10800000
  
  # Require same IP for session
  validateIP: true
  
  # Save sessions across restarts
  persistSession: true
  
  # Cleanup interval in minutes
  cleanupInterval: 30
  
  # Security Settings
  security:
  
  # "bcrypt" (recommended) or "sha256"
  hashingAlgorithm: "bcrypt"
  
  # BCrypt work factor (higher = more secure but slower)
  bcryptWorkFactor: 12
  
  # Enable anti-impersonation
  antiImpersonation: true
  
  # Block commands before auth
  blockCommands: true
  
  # Block tab completion before auth
  blockTabComplete: true
  
  # Hide from tab list before auth
  hideFromTabList: true
  
  # Make invisible before auth
  makeInvisible: true
  
  # Pre-Login Restrictions
 restrictions:
  blockMovement: true
  blockJump: true
  blockItemDrop: true
  blockItemPickup: true
  blockBreak: true
  blockPlace: true
  blockInventory: true
  blockChat: true
  preventDamage: true
  blockEntityInteraction: true
  applyBlindness: false
  
  # Reminder interval in seconds
  reminderInterval: 5
  
  # Bedrock Settings
  bedrock:
  enabled: true
  
  # Prefix for Bedrock players (must match Floodgate)
  prefix: "."
  
  # Extended timeout for mobile players
  extendedTimeout: 120
  
  # Auto-login for linked accounts
  autoLoginLinked: false
  
  # Message Settings
  messages:
  # Show titles for important messages
  useTitle: true
  
  title:
    fadeIn: 10    # ticks
    stay: 70      # ticks
    fadeOut: 20   # ticks
  
  # Broadcast successful logins
  broadcastLogin: true
  broadcastFormat: "&a{player} &7successfully logged in!"
  
  # Use action bar for reminders
  useActionBar: true
  
  # Backup Settings
  backup:
  enabled: true
  
  # Interval in hours
  interval: 24
  
  # Max backups to keep
  maxBackups: 7
  
  # Backup folder
  folder: "backups"
  
 # Purge Settings

purge:
  enabled: false
  
  # Days of inactivity before purge
  inactiveDays: 90
  
  # Run on startup
  onStartup: false
  
  # Protect accounts with email
  protectWithEmail: true
  
  
  # 📧 Email Configuration (SMTP)
#       Gmail Setup

``` Step 1: Enable 2-Factor Authentication on your Google account 
Step 2: Generate App Password


  Go to: https://myaccount.google.com/apppasswords
  Select "Mail" and "Other (Custom name)"
  Enter "GAuth Minecraft Server"
  Click "Generate"
  Copy the 16-character password
  Step 3: Configure in config.yml
  ```
  email:
  enabled: true
  
  smtp:
    host: "smtp.gmail.com"
    port: 587
    useTLS: true
    useSSL: false
    
    auth:
      enabled: true
      username: "your-email@gmail.com"
      password: "xxxx xxxx xxxx xxxx"  # App password (remove spaces)
    
    connectionTimeout: 10000
    readTimeout: 10000
  
  sender:
    email: "your-email@gmail.com"
    name: "My Minecraft Server"
  
  otp:
    length: 6
    validityMinutes: 10
    maxAttempts: 3
    cooldownMinutes: 2
  
 # Outlook/Hotmail Setup

smtp:
  host: "smtp.office365.com"
  port: 587
  useTLS: true
  useSSL: false

# Yahoo Mail Setup

smtp:
  host: "smtp.mail.yahoo.com"
  port: 587
  useTLS: true
  useSSL: false
  
 # Note: Yahoo requires an app password. Generate it in Yahoo Account Settings.
  
 # Custom SMTP Server

smtp:
  host: "mail.yourdomain.com"
  port: 587
  useTLS: true
  useSSL: false

#Testing Email
# Use the admin command:

``` /gauth testemail your-email@example.com 
```

# 🔔 Discord Webhook Setup

# Step 1: Create Webhook
Open your Discord server
Go to Server Settings → Integrations → Webhooks
Click "New Webhook"
Name it "GAuth Security"
Select the channel for notifications
Copy the Webhook URL
```
# Step 2: Configure in config.yml
discord:
  enabled: true
  
  webhookURL: "https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN"
  
  notifications:
    onLogin: true
    onRegister: true
    onFailedLogin: true
    onPasswordReset: true
    onBruteForceDetected: true
  
  embed:
    color: "#00FF00"
    footerText: "GAuth Security System"
```

#Notification Types


# Event	              # Description
🟢 Plugin Started  ```	Server startup notification
✅ Player Login.   	Successful login
📝 New Registration	 New account created
⚠️ Failed Login	  Wrong password attempt
🔑 Password Reset   Password changed via OTP
🚨 Brute Force	  Multiple failed attempts
🚨 Impersonation.  	Session hijack attempt
🔒 Account Locked ```	 Account locked out



# ❓ Frequently Asked Questions

# Q: Does this work with premium/online-mode servers?
A: GAuth is designed for offline-mode servers. In online-mode, Mojang already authenticates players. However, GAuth can add an extra layer of protection even on online-mode if desired.


# Q: Can admins bypass authentication?
A: No. ALL players must authenticate, including admins and operators. This is a security feature, not a bug.


# Q: What if I forget my password?
A: If you have an email set (/setemail), use /resetpassword to receive an OTP. If no email is set, ask an admin to use /gauth setpassword <player> <newpassword>.


# Q: How long do sessions last?
A: Default is 3 hours (10800000 milliseconds). Configurable via session.duration.


# Q: Can I use MySQL instead of SQLite?
A: Yes! Change database.type to mysql and configure the connection details.


# Q: Is it compatible with BungeeCord/Velocity?
A: Currently single-server only. Cross-server session sync is planned for future versions.


# Q: What happens if the database is corrupted?
A: Restore from a backup in plugins/GAuth/backups/. Enable auto-backups to prevent data loss.


# Q: Can players have multiple accounts?
A: By default, limited to 3 accounts per IP. Change authentication.registration.maxAccountsPerIP or grant gauth.bypass.ipLimit permission.


# Q: How secure is the password storage?
A: Passwords are hashed using BCrypt with configurable work factor. Even if the database is compromised, passwords cannot be recovered.


# Q: Does it work with nickname plugins?
A: Yes. GAuth uses the original username for authentication, not display names.


# 📈 Performance Tips
# For Large Servers (50+ players)
1. Use MySQL instead of SQLite
2. Increase session cleanup interval
3. Reduce reminder frequency
4. Consider disabling some Discord notifications

# Optimal MySQL Pool Settings
mysql:
  pool:
    maximumPoolSize: 10
    minimumIdle: 2
    connectionTimeout: 30000

# Reduce Memory Usage

advanced:
  enableCache: true
  cacheExpiry: 15       # Reduce cache time
  asyncDatabase: true   # Keep this true!