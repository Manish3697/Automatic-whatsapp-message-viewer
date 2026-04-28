# Automatic-whatsapp-message-viewer

To run this:
# 1. Create a project folder
mkdir whatsapp-monitor && cd whatsapp-monitor

# 2. Initialize npm
npm init -y

# 3. Install dependencies
npm install whatsapp-web.js qrcode-terminal

# 4. Save the code above as whatsapp-monitor.js

# 5. Run it
node whatsapp-monitor.js

# 6. Scan the QR code shown in terminal with your WhatsApp
#    (WhatsApp app > Linked Devices > Link a Device)

# 7. Keep it running — use pm2 to keep it always alive:
npm install -g pm2
pm2 start whatsapp-monitor.js --name "whatsapp-monitor"
pm2 save
pm2 startup  # Makes it auto-start on reboot
