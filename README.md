# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## Deployment on AWS EC2

To deploy this application on an AWS EC2 instance:

1. Launch an EC2 instance (e.g., Amazon Linux 2 or Ubuntu) with appropriate security groups (allow HTTP/HTTPS on port 80/443, SSH on 22).

2. Connect to your EC2 instance via SSH.

3. Install Node.js (version 18 or later recommended):
   ```
   # For Amazon Linux 2
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
   source ~/.bashrc
   nvm install node
   nvm use node
   ```

4. Install PM2 globally:
   ```
   npm install -g pm2
   ```

5. Clone or upload your project code to the EC2 instance.

6. Navigate to the project directory and install dependencies:
   ```
   npm install
   ```

7. Build the application for production:
   ```
   npm run build
   ```

8. Start the application using PM2:
   ```
   pm2 start ecosystem.config.cjs
   ```

9. Save the PM2 configuration to restart on reboot:
   ```
   pm2 save
   pm2 startup
   ```
   Follow the instructions provided by `pm2 startup` to enable PM2 to start on system boot.

10. (Optional) Set up a reverse proxy with Nginx for better performance and SSL:
    - Install Nginx: `sudo yum install nginx` (Amazon Linux) or `sudo apt install nginx` (Ubuntu)
    - Configure Nginx to proxy to port 3000
    - Obtain SSL certificate using Let's Encrypt

The application will be running on port 3000. You can access it via your EC2 instance's public IP or domain.
