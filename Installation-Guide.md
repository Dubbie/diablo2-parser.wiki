# Installation Guide

This guide will walk you through setting up the Diablo 2 Parser project using **ddev** for local development.

## Prerequisites

Before installing, ensure you have the following tools installed:

- **Docker** (required for ddev)  
  You can install Docker from the [official Docker website](https://www.docker.com/).
- **ddev**  
  Install ddev by following the instructions [here](https://ddev.readthedocs.io/en/stable/#installation).
- **Git** (optional but recommended)

## Cloning the Repository

Clone the Diablo 2 Parser repository from GitHub:

```
git clone https://github.com/dubbie/diablo2-parser.git
cd diablo2-parser
```

## Setting Up with ddev

Once you've cloned the repository, follow these steps to set up the local development environment using ddev:

1. **Initialize ddev**:  
   Inside your project directory, run:

   ```
   ddev config
   ```

   This will create a `.ddev` folder and prompt you for some configuration options. For example:
   
   - Project Name: `diablo2-parser`
   - Docroot Location: `/` (if the project’s root directory is correct)
   - Project Type: Choose the appropriate type (e.g., `php`, `nodejs`, etc.)

2. **Expose Vite ports**  
   To make Vite work with the project, you will have to expose the ports via `.ddev/config.yaml`:

   ```
   # .ddev/config.yaml
   web_extra_exposed_ports:
     - name: node-vite
       container_port: 5173
       http_port: 5172
       https_port: 5173
   ```


3. **Start the ddev environment**:  
   After configuration, run:

   ```
   ddev start
   ```

   This will set up the local environment using Docker containers.

3. **Install Project Dependencies**:  
   Once ddev is up, you can install your project’s dependencies inside the ddev container. Use either `npm` or `yarn`:

   ```
   ddev npm install
   ```

4. **Run the Project**:  
   After the dependencies are installed, you can run the project:

   ```
   ddev npm run dev
   ```

   This will start the development server, and you can access it via the URL provided by ddev (usually `http://diablo2-planner.ddev.site/`).

## Additional Commands

- **Stopping the Environment**:  
   To stop the ddev environment when you’re done working:

   ```
   ddev stop
   ```

- **Rebuild the Environment**:  
   If you make changes to the `ddev` configuration, rebuild the environment:

   ```
   ddev restart
   ```

---

### Next Steps

Once the project is up and running, check out the [[Usage Instructions]] to learn how to use the Diablo 2 Parser.
