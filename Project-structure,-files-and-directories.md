## Project structure, files and directories

### Files and directories

| Name                                                       | Description                                                                                                                                           |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| [checker](checker)                                         | All main program code                                                                                                                                 |
| [checker/units](checker/units)                             | Custom errors, handlers and csv file readers                                                                                                          |
| [checker/units/controller.py](checker/units/controller.py) | Single site request handler                                                                                                                           |
| [checker/units/exceptions.py](checker/units/exceptions.py) | Custom errors                                                                                                                                         |
| [checker/&#95;&#95;init&#95;&#95;.py](checker/__init__.py) | Main project initialization file                                                                                                                      |
| [checker/config.py](checker/config.py)                     | Application configuration (regular expressions, log formats, etc.)                                                                                    |
| [checker/display.py](checker/display.py)                   | Web part of the application, responsible for outputting data to the console                                                                           |
| [app.py](app.py)                                           | Code (in some cases an example) that performs the function of deploying an application                                                                |
| [requirements.txt](requirements.txt)                       | Libraries required to use the application                                                                                                             |
| [Dockerfile](Dockerfile)                                   | Docker application image                                                                                                                              |
| [run.sh](run.sh)                                           | a bash script that deploys and executes a docker container if docker is available (otherwise, the library is installed and the app.py starts working) |

### Structure

```
.
├── checker
│   ├── units             
│   │   ├── __init__.py        
│   │   ├── controller.py
│   │   ├── exceptions.py
│   │   ├── exceptions.py
│   │   └── reader.py
│   ├── __init__.py
│   ├── config.py
│   ├── display.py
│   └── sitestatuschecker.py 
├── app.py
├── run.sh
├── README.md
├── .gitignore
├── Dockerfile
├── LICENCE.md
├── .dockerignore
└── requirements.txt
```
