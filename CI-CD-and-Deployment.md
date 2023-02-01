DevOps team will usually manage the deployments of web applications. However, if required the developers can also setup the CI/CD pipelines and deployments on their own by using this resource.

## Deployment source
The deployment source is the location of your source code from which the pipelines are triggered. In the case of CTK, it will usually be individual repository. In the case of development and testing, it will usually be your local machine. Before deploying any code, it is necessary to test the code in your local machine so that the pipelines won't be affected in case of errors. Usually the production deployment is done on the `main` branch and development deployment is performed on `develop` branch. However, this can be changed according to the maintainers choice.  

You can refer [GitHub's official documentation](https://docs.github.com/en/rest/deployments?apiVersion=2022-11-28) for deployment. However, deployments will defer from project to project and you can easily find a documentation for performing deployment from the official website of the technology being used.  

Sample scripts can be found at [Scripts/deployment](https://github.com/chalmersteknologkonsulter/Scripts/tree/main/deployment) repository

## Build pipeline
Once the deployment source (GitHub) and deployment scripts is ready, you can work on developing a build pipeline. The build pipeline takes your source code from the deployment source and performs a series of tasks like compiling, minifying HTML and JavaScript, testing, and packaging components to make the application ready to run. The commands it executes vary based on the programming language used. The pipeline can run on a build server like GitHub actions pipelines or be executed locally.  

A sample pipeline configuration for both frontend and backend can be found in the [Scripts/github/workflows](https://github.com/chalmersteknologkonsulter/Scripts/tree/main/github/workflow). Feel free to modify according to the requirement of your pipeline design.

## Deployment mechanism
The deployment process involves placing the completed application in the /home/site/wwwroot directory of the web app. This directory is a shared storage space accessible by all instances of the web app. When the deployment process updates this directory, the instances receive a notification to synchronize the new files. In our case, it can either be performed using GitHub pull or by using [FTP](https://github.com/marketplace/actions/ftp-deploy) and WebDeploy. You can checkout other options through [GitHub marketplace actions](https://github.com/marketplace?type=actions) search.

---

> EDITABLE SECTION (Above section can be removed once you start editing the below section)

## CI/CD pipeline setup
> Add the documentation for setting up your CI/CD pipeline. Useful while migrating from CTK organisation repository to clients deployment source. (_remove this line while editing_)

## Deployment documentation
> Add the documentation for running the deployment script or any other alternative solution used for deploying your application. (_remove this line while editing_)

## Cloud provider
> Document which cloud provider is being used and document the workflow for setting up the environment on the cloud. (_remove this line while editing_)

