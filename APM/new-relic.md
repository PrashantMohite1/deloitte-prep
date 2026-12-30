

### New Relic Practical 

```
mkdir C:\APM-Lab
cd C:\APM-Lab

git clone https://github.com/spring-projects/spring-petclinic.git

cd spring-petclinic
```

```
.\mvnw.cmd clean package
```



**Download NewRelic java jar**

```
New-Item -ItemType Directory -Force C:\tools | Out-Null

Invoke-WebRequest `
  -Uri "https://download.newrelic.com/newrelic/java-agent/newrelic-agent/current/newrelic-java.zip" `
  -OutFile "$env:TEMP\newrelic-java.zip"
```


```
newrelic
 ├── newrelic.jar
 └── newrelic.yml
```


notepad C:\tools\newrelic\newrelic.yml

```
common: &default_settings

  license_key: 'YOUR_ACTUAL_LICENSE_KEY'

  agent_enabled: true

  app_name: 'PetClinic-APM-Lab'

  log_level: finest

  log_file_name: newrelic_agent.log

  log_file_path: 'C:\tools\newrelic\logs'
```




**Run the agent jar and application jar together**


```
cd C:\APM-Lab\spring-petclinic

$appJar = Get-ChildItem .\target\spring-petclinic-*.jar |
    Select-Object -First 1

java "-javaagent:C:\tools\newrelic\newrelic.jar" `
     -jar $appJar.FullName
```


check new relic dashboard
- open `https://one.newrelic.com/`  >> 


