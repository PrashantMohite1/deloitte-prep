
Before writing a pipeline, Understand these four terms.

GitHub Actions has four main building blocks:

1. Workflow
Complete pipeline
The complete automation process. For example, your entire Java application CI/CD pipeline.

1. Job
Group of tasks
A group of tasks that run on a runner. For example, Build Job or Deploy Job.

1. Step
Individual task
One particular command or operation inside a job. For example, mvn clean package.

1. Runner
Execution machine
The actual VM or machine where your commands execute.



### Github Action Notes

here we have to write pipeline in yaml file in that repository
```
.github/workflows/pipeline-workflow-code.yml
```

so basically if we want pipeline code in one repo and access another repos while building binaries 
>> then we can use checkout code in that pipeline
```
      - name: Checkout Repo3
        uses: actions/checkout@v7
        with:
          repository: PrashantMohite1/repo3
          ref: main
          token: ${{ secrets.CROSS_REPO_READ_TOKEN }}
          path: repo3
```


#### Runners 
runners are the actual machine where pipeline will run commands 

1. for github managed default runner

```
jobs:
  learn-runner:
    runs-on: ubuntu-latest
```

3. Larger GitHub-hosted runners (github managed subtype)
    so this runners are the custom vm size selection runners 
    this runners available only for organisation account not for individual account
    
2. for self hosted ec2 runner 
- go to github repo 
- Go to Settings → Actions → Runners.
- Click New self-hosted runner.
- this will give all the steps to install runner application on ec2 and setup steps
   
```
jobs:
  ec2-runner-test:
    name: Execute Job on AWS EC2

    # Select your EC2 self-hosted runner - here make sure we have given all the labels of our runner
    runs-on: [self-hosted, linux, x64, aws-ec2]  

```


