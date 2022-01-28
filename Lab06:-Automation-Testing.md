## Problem Statement

- Setup a CI CD pipeline for automated testing.
- Use dependencies check in the pipeline to identify vulnerabilities.

## Solution:
- Login to the Jenkins Server.

- Click on New Item.

![](https://github.com/manishjesani1/DevSecOps/wiki/images/lab6/jen1.png)

- Enter the Project Name, select Pipeline and click Ok.

![](https://github.com/manishjesani1/DevSecOps/wiki/images/lab6/jen3.png)

- Scroll Down to the Definition and paste the below pipeline script code and click save.

```shell

pipeline {
    agent any
    stages {
        stage('clone') {
            steps {
                git branch: 'ninja', url: 'https://github.com/opstree/spring3hibernate'
            }
        }
        stage('credential scan') {
            steps {
                sh "gitleaks detect"
            }
        }
        stage('build'){
            steps {
                sh "mvn clean compile"
            }
        }
        stage('sast scanning') {
            steps {
                dependencyCheck additionalArguments: '--scan . --format html', odcInstallation: 'dependency-check'
            }
        }
    }
}
```

![](https://github.com/manishjesani1/DevSecOps/wiki/images/lab6/jen4.png)

- Click on Build Now To run the Pipeline.

![](https://github.com/manishjesani1/DevSecOps/wiki/images/lab6/jen5.png)
