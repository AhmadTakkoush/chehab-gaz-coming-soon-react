# Nginx Configuration for Chehab Gaz Coming Soon

## Server Path Setup

The application expects the logo to be located at:
```
/opt/sites/site1/chehab-gaz-coming-soon-react/images/logo.png
```

## Nginx Configuration

Your nginx configuration should have the document root set to:
```
/opt/sites/site1/chehab-gaz-coming-soon-react
```

### Example Nginx Server Block

```nginx
server {
    listen 80;
    server_name your-domain.com;
    
    root /opt/sites/site1/chehab-gaz-coming-soon-react;
    index index.html;
    
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    location /images/ {
        alias /opt/sites/site1/chehab-gaz-coming-soon-react/images/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
    
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

## Directory Structure

After deployment, your server should have this structure:
```
/opt/sites/site1/chehab-gaz-coming-soon-react/
├── index.html
├── assets/
├── images/
│   └── logo.png          ← Logo file should be here
└── (other build files)
```

## Steps to Deploy

1. **Build the React project:**
   ```bash
   npm run build
   ```

2. **Copy build files to server:**
   ```bash
   # Copy dist/ contents to /opt/sites/site1/chehab-gaz-coming-soon-react/
   ```

3. **Ensure images directory exists:**
   ```bash
   mkdir -p /opt/sites/site1/chehab-gaz-coming-soon-react/images
   ```

4. **Copy logo to images directory:**
   ```bash
   cp logo.png /opt/sites/site1/chehab-gaz-coming-soon-react/images/
   ```

5. **Reload nginx:**
   ```bash
   sudo nginx -t
   sudo systemctl reload nginx
   ```

## Verification

After setup, verify the logo is accessible at:
- `http://your-domain.com/images/logo.png`

The React app will automatically load the logo from `/images/logo.png`.
