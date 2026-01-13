To deploy server on **Render**, you need to follow these steps:

1. Create an account on **Render** (https://render.com).

2. On **Render**, create a new project.

3. In this new Project, create a new **Web Service**.

4. On ***Public Git Repository*** tab, provide the public URL of your github project and press **Connect** button.

5. You should provide info about your project:
   - Name
   - Language: (Choose Node)
   - Branch: (main)
   - Region: Example (Frankfurt)
   - Root Directory: Write the root folder of project. Example (backend)
   - Build Command: (npm install)
   - Start Command: Write start command of your project based on `package.json`.Example (**npm start / npm run dev**)


6. In **Instance Type** section, choose an option based on requirement. Example (**Free instance**).

7. In **Environment Variables** Section, provide info that are in your `.env` file for production mode.

8. Press **Deploy Web Service** button.

Your service will be deployed and it give you a **URL** for your service to access it.Example: https://habit-tracker-17sr.onrender.com
